<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=no">
    <title>Tiny Delta Operators: Jungle Strike</title>
    <style>
        body { margin: 0; overflow: hidden; background: #050e07; font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif; touch-action: none; }
        #ui { position: absolute; top: 15px; left: 15px; color: #fff; text-shadow: 1px 1px 4px #000; pointer-events: none; z-index: 10; }
        .unit-card { background: rgba(5, 20, 10, 0.75); padding: 8px 12px; border-left: 4px solid #00ff66; margin-bottom: 6px; border-radius: 4px; font-size: 11px; letter-spacing: 1px; }
        #joystick-zone { position: absolute; bottom: 30px; left: 30px; width: 120px; height: 120px; background: rgba(255, 255, 255, 0.1); border: 2px solid rgba(0, 255, 102, 0.4); border-radius: 50%; z-index: 20; }
        #joystick-knob { position: absolute; top: 35px; left: 35px; width: 50px; height: 50px; background: rgba(0, 255, 102, 0.6); border-radius: 50%; box-shadow: 0 0 10px #00ff66; }
        #crosshair { position: absolute; top: 50%; left: 50%; width: 10px; height: 10px; transform: translate(-50%, -50%); pointer-events: none; border: 1px solid rgba(255,0,0,0.3); border-radius: 50%; }
    </style>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
</head>
<body>

    <div id="ui">
        <h3 style="margin:0 0 5px 0; color:#00ff66; font-size: 14px;">DELTA SQUAD // OPERATION JUNGLE</h3>
        <div class="unit-card">OPERATOR 1: ENGAGED [PATRIOT]</div>
        <div class="unit-card">OPERATOR 2: ENGAGED [GHOST]</div>
    </div>

    <div id="joystick-zone">
        <div id="joystick-knob"></div>
    </div>

    <script>
        // --- 1. SCENE, CAMERA & RENDERER SETUP ---
        const scene = new THREE.Scene();
        scene.background = new THREE.Color(0x0a1a0f);
        scene.fog = new THREE.FogExp2(0x0a1a0f, 0.015); // Jungle Mist

        const aspect = window.innerWidth / window.innerHeight;
        const camera = new THREE.PerspectiveCamera(45, aspect, 0.1, 1000);
        
        const renderer = new THREE.WebGLRenderer({ antialias: true, powerPreference: "high-performance" });
        renderer.setSize(window.innerWidth, window.innerHeight);
        renderer.shadowMap.enabled = true;
        renderer.shadowMap.type = THREE.PCFSoftShadowMap;
        renderer.toneMapping = THREE.ACESFilmicToneMapping;
        document.body.appendChild(renderer.domElement);

        // --- 2. LIGHTING ---
        const ambientLight = new THREE.AmbientLight(0x2d4a35, 1.2);
        scene.add(ambientLight);

        const sunLight = new THREE.DirectionalLight(0xfffaed, 2.0);
        sunLight.position.set(30, 50, 20);
        sunLight.castShadow = true;
        sunLight.shadow.mapSize.width = 2048;
        sunLight.shadow.mapSize.height = 2048;
        sunLight.shadow.camera.near = 0.5;
        sunLight.shadow.camera.far = 150;
        const d = 40;
        sunLight.shadow.camera.left = -d;
        sunLight.shadow.camera.right = d;
        sunLight.shadow.camera.top = d;
        sunLight.shadow.camera.bottom = -d;
        scene.add(sunLight);

        // --- 3. JUNGLE TERRAIN & FOLIAGE ---
        const terrainGeo = new THREE.PlaneGeometry(150, 150, 64, 64);
        const terrainMat = new THREE.MeshStandardMaterial({ color: 0x1e331e, roughness: 0.9, metalness: 0.1 });
        const terrain = new THREE.Mesh(terrainGeo, terrainMat);
        terrain.rotation.x = -Math.PI / 2;
        terrain.receiveShadow = true;
        scene.add(terrain);

        // Procedural Trees & Jungle Vegetation
        function createPalmTree(x, z) {
            const treeGroup = new THREE.Group();
            
            // Trunk
            const trunkGeo = new THREE.CylinderGeometry(0.3, 0.5, 7, 8);
            const trunkMat = new THREE.MeshStandardMaterial({ color: 0x3d2817, roughness: 0.9 });
            const trunk = new THREE.Mesh(trunkGeo, trunkMat);
            trunk.position.y = 3.5;
            trunk.castShadow = true;
            treeGroup.add(trunk);

            // Leaves Canopy
            const leafMat = new THREE.MeshStandardMaterial({ color: 0x0f521d, roughness: 0.6, side: THREE.DoubleSide });
            for(let i=0; i<6; i++) {
                const leafGeo = new THREE.PlaneGeometry(2, 5);
                const leaf = new THREE.Mesh(leafGeo, leafMat);
                leaf.position.set(0, 7, 0);
                leaf.rotation.x = Math.PI / 3;
                leaf.rotation.y = (Math.PI / 3) * i;
                leaf.castShadow = true;
                treeGroup.add(leaf);
            }

            treeGroup.position.set(x, 0, z);
            scene.add(treeGroup);
        }

        // Generate Random Jungle
        for(let i=0; i<45; i++) {
            let rx = (Math.random() - 0.5) * 130;
            let rz = (Math.random() - 0.5) * 130;
            if(Math.sqrt(rx*rx + rz*rz) > 15) createPalmTree(rx, rz); // Clear spawn area
        }

        // --- 4. DETAILED HUMAN CHARACTER BUILDER ---
        function createDetailedSoldier(isDelta = true) {
            const soldier = new THREE.Group();

            const skinMat = new THREE.MeshStandardMaterial({ color: 0xd2a679, roughness: 0.7 });
            const camoMat = isDelta 
                ? new THREE.MeshStandardMaterial({ color: 0x4b5320, roughness: 0.8 }) // Delta Camo
                : new THREE.MeshStandardMaterial({ color: 0x2b2b2b, roughness: 0.8 }); // Hostile Uniform

            const gearMat = new THREE.MeshStandardMaterial({ color: 0x1a1a1a, roughness: 0.5 });
            const nvgMat = new THREE.MeshStandardMaterial({ color: 0x00ff66, emissive: 0x00ff66, emissiveIntensity: 0.8 });

            // Torso & Tactical Vest
            const torso = new THREE.Mesh(new THREE.BoxGeometry(0.7, 0.9, 0.4), camoMat);
            torso.position.y = 1.35;
            torso.castShadow = true;
            soldier.add(torso);

            const vest = new THREE.Mesh(new THREE.BoxGeometry(0.75, 0.6, 0.45), gearMat);
            vest.position.y = 1.35;
            torso.add(vest);

            // Head & Face
            const head = new THREE.Mesh(new THREE.BoxGeometry(0.45, 0.45, 0.45), skinMat);
            head.position.y = 0.7;
            torso.add(head);

            // Tactical Helmet & NVG
            const helmet = new THREE.Mesh(new THREE.BoxGeometry(0.5, 0.25, 0.5), gearMat);
            helmet.position.y = 0.15;
            head.add(helmet);

            if(isDelta) {
                const nvg = new THREE.Mesh(new THREE.BoxGeometry(0.35, 0.12, 0.25), nvgMat);
                nvg.position.set(0, 0, 0.25);
                head.add(nvg);
            }

            // Limbs Setup (For Animation)
            const legGeo = new THREE.BoxGeometry(0.25, 0.7, 0.25);
            const armGeo = new THREE.BoxGeometry(0.2, 0.65, 0.2);

            const leftLeg = new THREE.Mesh(legGeo, camoMat);
            leftLeg.position.set(-0.2, 0.45, 0);
            leftLeg.castShadow = true;
            soldier.add(leftLeg);

            const rightLeg = new THREE.Mesh(legGeo, camoMat);
            rightLeg.position.set(0.2, 0.45, 0);
            rightLeg.castShadow = true;
            soldier.add(rightLeg);

            const leftArm = new THREE.Mesh(armGeo, camoMat);
            leftArm.position.set(-0.45, 1.35, 0);
            soldier.add(leftArm);

            const rightArm = new THREE.Mesh(armGeo, camoMat);
            rightArm.position.set(0.45, 1.35, 0);
            soldier.add(rightArm);

            // Highly Detailed Weapon (Carbine Rifle)
            const rifleGroup = new THREE.Group();
            const bodyRifle = new THREE.Mesh(new THREE.BoxGeometry(0.1, 0.12, 0.7), gearMat);
            const barrel = new THREE.Mesh(new THREE.CylinderGeometry(0.02, 0.02, 0.3), gearMat);
            barrel.rotation.x = Math.PI / 2;
            barrel.position.set(0, 0.02, 0.45);
            const scope = new THREE.Mesh(new THREE.CylinderGeometry(0.03, 0.03, 0.15), gearMat);
            scope.rotation.x = Math.PI / 2;
            scope.position.set(0, 0.08, 0);

            rifleGroup.add(bodyRifle, barrel, scope);
            rifleGroup.position.set(0.2, 1.2, 0.3);
            soldier.add(rifleGroup);

            soldier.userData = { leftLeg, rightLeg, leftArm, rightArm, torso };
            return soldier;
        }

        // Squad Container
        const squad = new THREE.Group();
        const op1 = createDetailedSoldier(true);
        const op2 = createDetailedSoldier(true);
        op2.position.set(1.2, 0, -0.8);

        squad.add(op1);
        squad.add(op2);
        squad.position.set(0, 0, 20);
        scene.add(squad);

        // --- 5. ENEMY FORTIFIED BASE (Bunkers & Towers) ---
        function createBunker(x, z) {
            const baseGroup = new THREE.Group();

            // Concrete Bunker Wall
            const bunkerGeo = new THREE.BoxGeometry(8, 3, 5);
            const bunkerMat = new THREE.MeshStandardMaterial({ color: 0x555555, roughness: 0.9 });
            const bunker = new THREE.Mesh(bunkerGeo, bunkerMat);
            bunker.position.y = 1.5;
            bunker.castShadow = true;
            bunker.receiveShadow = true;
            baseGroup.add(bunker);

            // Slit Window
            const slit = new THREE.Mesh(new THREE.BoxGeometry(4, 0.4, 0.2), new THREE.MeshBasicMaterial({ color: 0x000000 }));
            slit.position.set(0, 2, 2.51);
            baseGroup.add(slit);

            // Watch Tower
            const towerLegMat = new THREE.MeshStandardMaterial({ color: 0x2a1a08 });
            for(let i=0; i<4; i++) {
                const leg = new THREE.Mesh(new THREE.CylinderGeometry(0.15, 0.15, 8), towerLegMat);
                leg.position.set((i%2==0?2.5:-2.5), 4, (i<2?2.5:-2.5));
                baseGroup.add(leg);
            }

            const platform = new THREE.Mesh(new THREE.BoxGeometry(6, 0.3, 6), bunkerMat);
            platform.position.y = 8;
            baseGroup.add(platform);

            // Enemy Guard on Tower
            const enemyGuard = createDetailedSoldier(false);
            enemyGuard.position.set(0, 8.1, 0);
            baseGroup.add(enemyGuard);

            baseGroup.position.set(x, 0, z);
            scene.add(baseGroup);
        }

        createBunker(0, -25);

        // --- 6. VIRTUAL JOYSTICK & MOVEMENT LOGIC ---
        let joystickMove = { x: 0, y: 0 };
        const zone = document.getElementById('joystick-zone');
        const knob = document.getElementById('joystick-knob');
        let dragging = false;

        zone.addEventListener('pointerdown', (e) => { dragging = true; });
        window.addEventListener('pointermove', (e) => {
            if(!dragging) return;
            const rect = zone.getBoundingClientRect();
            let dx = e.clientX - (rect.left + 60);
            let dy = e.clientY - (rect.top + 60);
            let dist = Math.min(Math.sqrt(dx*dx + dy*dy), 40);
            let angle = Math.atan2(dy, dx);

            knob.style.transform = `translate(${Math.cos(angle)*dist}px, ${Math.sin(angle)*dist}px)`;
            joystickMove.x = (Math.cos(angle) * dist) / 40;
            joystickMove.y = (Math.sin(angle) * dist) / 40;
        });

        window.addEventListener('pointerup', () => {
            dragging = false;
            knob.style.transform = `translate(0px, 0px)`;
            joystickMove = { x: 0, y: 0 };
        });

        // --- 7. ANIMATION & GAME LOOP ---
        let walkTimer = 0;

        function animate() {
            requestAnimationFrame(animate);

            // Movement & Rotation
            if (Math.abs(joystickMove.x) > 0.1 || Math.abs(joystickMove.y) > 0.1) {
                const speed = 0.12;
                squad.position.x += joystickMove.x * speed;
                squad.position.z += joystickMove.y * speed;

                // Rotate Squad towards movement direction
                const angle = Math.atan2(joystickMove.x, joystickMove.y);
                squad.rotation.y = angle;

                // Walking Animation Cycle
                walkTimer += 0.25;
                [op1, op2].forEach(op => {
                    op.userData.leftLeg.rotation.x = Math.sin(walkTimer) * 0.6;
                    op.userData.rightLeg.rotation.x = -Math.sin(walkTimer) * 0.6;
                    op.userData.leftArm.rotation.x = -Math.sin(walkTimer) * 0.4;
                    op.userData.rightArm.rotation.x = Math.sin(walkTimer) * 0.4;
                });
            } else {
                // Reset Pose
                [op1, op2].forEach(op => {
                    op.userData.leftLeg.rotation.x = 0;
                    op.userData.rightLeg.rotation.x = 0;
                });
            }

            // Smooth Eagle-Eye Follow Camera
            const cameraOffset = new THREE.Vector3(0, 18, 14);
            const targetCamPos = squad.position.clone().add(cameraOffset);
            camera.position.lerp(targetCamPos, 0.08);
            camera.lookAt(squad.position.x, squad.position.y + 1, squad.position.z);

            renderer.render(scene, camera);
        }

        animate();
    </script>
</body>
</html>

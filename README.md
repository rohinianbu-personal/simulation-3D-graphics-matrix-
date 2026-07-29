<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>3D Matrix Operations Simulation</title>

<script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>

<style>
    * {
        box-sizing: border-box;
    }

    body {
        margin: 0;
        font-family: Arial, sans-serif;
        background: linear-gradient(135deg, #10152f, #182848, #273b70);
        color: white;
    }

    header {
        text-align: center;
        padding: 18px;
        background: rgba(0,0,0,0.35);
        border-bottom: 2px solid #4fc3f7;
    }

    header h1 {
        margin: 0;
        font-size: 30px;
        color: #4fc3f7;
    }

    header p {
        margin: 8px 0 0;
        color: #ddd;
    }

    .main {
        display: grid;
        grid-template-columns: 1fr 380px;
        gap: 15px;
        padding: 15px;
        height: calc(100vh - 100px);
    }

    #canvasContainer {
        position: relative;
        min-height: 600px;
        border: 2px solid #4fc3f7;
        border-radius: 15px;
        overflow: hidden;
        background: radial-gradient(circle at center, #16234c, #080d20);
    }

    #info {
        position: absolute;
        top: 15px;
        left: 15px;
        background: rgba(0,0,0,0.65);
        padding: 12px 18px;
        border-radius: 10px;
        line-height: 1.6;
    }

    #objectPosition {
        color: #4fc3f7;
        font-weight: bold;
    }

    .panel {
        background: rgba(255,255,255,0.09);
        border: 1px solid rgba(255,255,255,0.2);
        border-radius: 15px;
        padding: 15px;
        overflow-y: auto;
    }

    .panel h2 {
        margin-top: 0;
        color: #81d4fa;
        font-size: 21px;
    }

    .section {
        background: rgba(0,0,0,0.25);
        padding: 12px;
        margin-bottom: 12px;
        border-radius: 12px;
    }

    .section h3 {
        margin: 0 0 10px;
        color: #ffeb3b;
    }

    button {
        border: none;
        border-radius: 8px;
        padding: 9px 12px;
        margin: 4px;
        color: white;
        background: #1976d2;
        cursor: pointer;
        font-weight: bold;
        transition: 0.2s;
    }

    button:hover {
        transform: scale(1.05);
        background: #42a5f5;
    }

    .move {
        background: #00897b;
    }

    .rotate {
        background: #8e24aa;
    }

    .scale {
        background: #ef6c00;
    }

    .reset {
        background: #d32f2f;
    }

    .matrix {
        display: grid;
        grid-template-columns: repeat(4, 1fr);
        gap: 5px;
        margin-top: 8px;
    }

    .matrix input {
        width: 100%;
        padding: 7px;
        border-radius: 5px;
        border: 1px solid #777;
        background: #101828;
        color: white;
        text-align: center;
        font-size: 14px;
    }

    .matrix-result {
        background: #071526;
        padding: 10px;
        border-radius: 8px;
        margin-top: 8px;
        overflow-x: auto;
    }

    .result-grid {
        display: grid;
        grid-template-columns: repeat(4, 1fr);
        gap: 5px;
    }

    .result-grid div {
        background: #1d3557;
        padding: 7px;
        text-align: center;
        border-radius: 5px;
    }

    .formula {
        background: #101828;
        padding: 10px;
        border-left: 4px solid #4fc3f7;
        margin-top: 8px;
        font-family: monospace;
        color: #fff59d;
    }

    .coordinate {
        display: grid;
        grid-template-columns: 1fr 1fr 1fr;
        gap: 6px;
    }

    .coordinate button {
        width: 100%;
    }

    label {
        font-size: 13px;
        color: #ddd;
    }

    @media(max-width: 900px) {
        .main {
            grid-template-columns: 1fr;
            height: auto;
        }

        #canvasContainer {
            height: 550px;
        }
    }
</style>
</head>

<body>

<header>
    <h1>🧮 3D Matrix Operations Simulation</h1>
    <p>Visualizing Translation, Rotation, Scaling & Matrix Multiplication</p>
</header>

<div class="main">

    <!-- 3D VIEW -->
    <div id="canvasContainer">

        <div id="info">
            <b>3D Object Position</b><br>
            X: <span id="xPos">0</span><br>
            Y: <span id="yPos">0</span><br>
            Z: <span id="zPos">0</span><br>
            <span id="objectPosition">Object at Origin</span>
        </div>

    </div>

    <!-- CONTROL PANEL -->
    <div class="panel">

        <!-- MOVEMENT -->
        <div class="section">
            <h3>🎮 1. Move Object</h3>

            <div class="coordinate">

                <button class="move" onclick="moveObject(-1,0,0)">
                    ⬅ Left
                </button>

                <button class="move" onclick="moveObject(1,0,0)">
                    ➡ Right
                </button>

                <button class="move" onclick="moveObject(0,1,0)">
                    ⬆ Up
                </button>

                <button class="move" onclick="moveObject(0,-1,0)">
                    ⬇ Down
                </button>

                <button class="move" onclick="moveObject(0,0,-1)">
                    🔍 Forward
                </button>

                <button class="move" onclick="moveObject(0,0,1)">
                    🔙 Back
                </button>

            </div>

            <div class="formula">
                Translation Matrix:<br><br>

                [ 1  0  0  Tx ]<br>
                [ 0  1  0  Ty ]<br>
                [ 0  0  1  Tz ]<br>
                [ 0  0  0   1 ]
            </div>
        </div>


        <!-- ROTATION -->
        <div class="section">

            <h3>🔄 2. Rotation</h3>

            <button class="rotate" onclick="rotateObject('x')">
                Rotate X
            </button>

            <button class="rotate" onclick="rotateObject('y')">
                Rotate Y
            </button>

            <button class="rotate" onclick="rotateObject('z')">
                Rotate Z
            </button>

        </div>


        <!-- SCALE -->
        <div class="section">

            <h3>📏 3. Scaling</h3>

            <button class="scale" onclick="scaleObject(1.2)">
                Zoom +
            </button>

            <button class="scale" onclick="scaleObject(0.8)">
                Zoom -
            </button>

        </div>


        <!-- TRANSFORMATION MATRIX -->
        <div class="section">

            <h3>📐 4. Current Transformation Matrix</h3>

            <div id="transformMatrix" class="matrix-result"></div>

        </div>


        <!-- MATRIX A -->
        <div class="section">

            <h3>🟦 5. Matrix A</h3>

            <div class="matrix" id="matrixA">

                <input value="1">
                <input value="2">
                <input value="3">
                <input value="4">

                <input value="5">
                <input value="6">
                <input value="7">
                <input value="8">

                <input value="9">
                <input value="10">
                <input value="11">
                <input value="12">

                <input value="13">
                <input value="14">
                <input value="15">
                <input value="16">

            </div>

        </div>


        <!-- MATRIX B -->
        <div class="section">

            <h3>🟩 6. Matrix B</h3>

            <div class="matrix" id="matrixB">

                <input value="16">
                <input value="15">
                <input value="14">
                <input value="13">

                <input value="12">
                <input value="11">
                <input value="10">
                <input value="9">

                <input value="8">
                <input value="7">
                <input value="6">
                <input value="5">

                <input value="4">
                <input value="3">
                <input value="2">
                <input value="1">

            </div>

            <button onclick="multiplyMatrices()">
                ✖️ Calculate A × B
            </button>

            <button onclick="randomMatrices()">
                🎲 Random Matrices
            </button>

            <div id="multiplicationResult"></div>

        </div>


        <!-- RESET -->
        <div class="section">

            <button class="reset" onclick="resetObject()">
                🔄 Reset Simulation
            </button>

        </div>

    </div>

</div>


<script>

/* =========================================================
   THREE.JS SETUP
========================================================= */

const container = document.getElementById("canvasContainer");

const scene = new THREE.Scene();

const camera = new THREE.PerspectiveCamera(
    60,
    container.clientWidth / container.clientHeight,
    0.1,
    1000
);

camera.position.set(10, 8, 14);
camera.lookAt(0, 0, 0);

const renderer = new THREE.WebGLRenderer({
    antialias: true
});

renderer.setSize(
    container.clientWidth,
    container.clientHeight
);

renderer.setPixelRatio(window.devicePixelRatio);

container.appendChild(renderer.domElement);


/* =========================================================
   LIGHT
========================================================= */

const ambientLight = new THREE.AmbientLight(0xffffff, 0.6);
scene.add(ambientLight);

const directionalLight = new THREE.DirectionalLight(
    0xffffff,
    1
);

directionalLight.position.set(5,10,8);
scene.add(directionalLight);


/* =========================================================
   GRID
========================================================= */

const grid = new THREE.GridHelper(
    30,
    30
);

scene.add(grid);


/* =========================================================
   AXES
========================================================= */

const axes = new THREE.AxesHelper(6);
scene.add(axes);


/* =========================================================
   3D OBJECT
========================================================= */

const geometry = new THREE.BoxGeometry(2,2,2);

const material = new THREE.MeshStandardMaterial({
    color: 0x00bcd4,
    metalness: 0.3,
    roughness: 0.3
});

const cube = new THREE.Mesh(
    geometry,
    material
);

scene.add(cube);


/* =========================================================
   CREATE EDGES
========================================================= */

const edges = new THREE.EdgesGeometry(geometry);

const lineMaterial = new THREE.LineBasicMaterial({
    color: 0xffffff
});

const wireframe = new THREE.LineSegments(
    edges,
    lineMaterial
);

cube.add(wireframe);


/* =========================================================
   POSITION UPDATE
========================================================= */

function updatePosition() {

    document.getElementById("xPos").innerText =
        cube.position.x.toFixed(2);

    document.getElementById("yPos").innerText =
        cube.position.y.toFixed(2);

    document.getElementById("zPos").innerText =
        cube.position.z.toFixed(2);

    document.getElementById("objectPosition").innerText =
        "Object moved to (" +
        cube.position.x.toFixed(1) + ", " +
        cube.position.y.toFixed(1) + ", " +
        cube.position.z.toFixed(1) +
        ")";

    updateTransformationMatrix();
}


/* =========================================================
   MOVE OBJECT
========================================================= */

function moveObject(x,y,z) {

    cube.position.x += x;
    cube.position.y += y;
    cube.position.z += z;

    updatePosition();
}


/* =========================================================
   ROTATION
========================================================= */

function rotateObject(axis) {

    const angle = Math.PI / 12;

    if(axis === "x")
        cube.rotation.x += angle;

    if(axis === "y")
        cube.rotation.y += angle;

    if(axis === "z")
        cube.rotation.z += angle;

    updateTransformationMatrix();
}


/* =========================================================
   SCALE
========================================================= */

function scaleObject(value) {

    cube.scale.multiplyScalar(value);

    updateTransformationMatrix();
}


/* =========================================================
   SHOW TRANSFORMATION MATRIX
========================================================= */

function updateTransformationMatrix() {

    cube.updateMatrix();

    const m = cube.matrix.elements;

    let html = `
    <div class="result-grid">
    `;

    for(let row=0; row<4; row++) {

        for(let col=0; col<4; col++) {

            html += `
                <div>
                ${m[col * 4 + row].toFixed(2)}
                </div>
            `;
        }
    }

    html += "</div>";

    document.getElementById(
        "transformMatrix"
    ).innerHTML = html;
}


/* =========================================================
   GET MATRIX VALUES
========================================================= */

function getMatrix(id) {

    const inputs =
        document.querySelectorAll(
            "#" + id + " input"
        );

    let matrix = [];

    for(let i=0; i<4; i++) {

        matrix[i] = [];

        for(let j=0; j<4; j++) {

            matrix[i][j] =
                parseFloat(
                    inputs[i*4+j].value
                ) || 0;
        }
    }

    return matrix;
}


/* =========================================================
   MATRIX MULTIPLICATION
========================================================= */

function multiplyMatrices() {

    const A = getMatrix("matrixA");
    const B = getMatrix("matrixB");

    let C = [];

    for(let i=0; i<4; i++) {

        C[i] = [];

        for(let j=0; j<4; j++) {

            C[i][j] = 0;

            for(let k=0; k<4; k++) {

                C[i][j] +=
                    A[i][k] * B[k][j];
            }
        }
    }


    let html = `
        <div class="matrix-result">

        <b style="color:#4fc3f7">
        Result: A × B
        </b>

        <br><br>

        <div class="result-grid">
    `;

    for(let i=0; i<4; i++) {

        for(let j=0; j<4; j++) {

            html += `
                <div>
                    ${C[i][j]}
                </div>
            `;
        }
    }

    html += `
        </div>

        <div class="formula">

        C<sub>ij</sub> =
        Σ A<sub>ik</sub>B<sub>kj</sub>

        <br><br>

        Each result element is obtained
        by multiplying a row of A with
        a column of B.

        </div>

        </div>
    `;

    document.getElementById(
        "multiplicationResult"
    ).innerHTML = html;
}


/* =========================================================
   RANDOM MATRICES
========================================================= */

function randomMatrices() {

    const containers = [
        "matrixA",
        "matrixB"
    ];

    containers.forEach(id => {

        const inputs =
            document.querySelectorAll(
                "#" + id + " input"
            );

        inputs.forEach(input => {

            input.value =
                Math.floor(
                    Math.random()*9
                ) + 1;

        });

    });

    multiplyMatrices();
}


/* =========================================================
   RESET
========================================================= */

function resetObject() {

    cube.position.set(0,0,0);

    cube.rotation.set(0,0,0);

    cube.scale.set(1,1,1);

    updatePosition();
}


/* =========================================================
   ANIMATION
========================================================= */

function animate() {

    requestAnimationFrame(animate);

    renderer.render(
        scene,
        camera
    );
}

animate();


/* =========================================================
   RESPONSIVE
========================================================= */

window.addEventListener(
    "resize",
    () => {

        camera.aspect =
            container.clientWidth /
            container.clientHeight;

        camera.updateProjectionMatrix();

        renderer.setSize(
            container.clientWidth,
            container.clientHeight
        );

    }
);


/* Initial */
updatePosition();

</script>

</body>
</html>

# BeyTech-jeopardy
const categories = [
    "Basics","Characters","Special Moves","Burst Facts","Logos","BeyTech"
];

const questions = {
    Basics: [
        {points:100, q:"What are the three types?", a:"Attack, Defense, Stamina"},
        {points:200, q:"Arena name?", a:"Beystadium"},
        {points:300, q:"What determines spin?", a:"Layer/Launcher"},
        {points:400, q:"Launch phrase?", a:"3, 2, 1 Let it Rip!"},
        {points:500, q:"Ways to win?", a:"Spin, Ring-Out, Burst"}
    ],
    Characters: [
        {points:100, q:"Main character?", a:"Valt Aoi"},
        {points:200, q:"Spriggan owner?", a:"Shu Kurenai"},
        {points:300, q:"Longinus owner?", a:"Lui Shirosagi"},
        {points:400, q:"Legendary Blader?", a:"Ryuga"},
        {points:500, q:"Balance-type user?", a:"Shu"}
    ],
    "Special Moves": [
        {points:100, q:"Valt’s move?", a:"Rush Shoot"},
        {points:200, q:"Lui’s move?", a:"Dragon Crash"},
        {points:300, q:"Ryuga’s move?", a:"Dragon Emperor Life Destructor"},
        {points:400, q:"Aiga’s move?", a:"Turbo Awakening"},
        {points:500, q:"Free’s move?", a:"Drain Spin"}
    ],
    "Burst Facts": [
        {points:100, q:"Burst release year?", a:"2015"},
        {points:200, q:"Main gimmick?", a:"Bursting apart"},
        {points:300, q:"GT chips series?", a:"Rise"},
        {points:400, q:"Double chassis series?", a:"Surge"},
        {points:500, q:"Spin-steal Bey?", a:"Fafnir"}
    ],
    Logos: [
        {points:100, q:"Official brand?", a:"Takara Tomy"},
        {points:200, q:"US brand?", a:"Hasbro"},
        {points:300, q:"WBBA = ?", a:"World Beyblade Battle Association"},
        {points:400, q:"Name a system?", a:"Layer/Dual Layer/GT"},
        {points:500, q:"Dragon motif line?", a:"Longinus/Dragoon"}
    ],
    BeyTech: [
        {points:100, q:"What is BeyTech known for?", a:"Clothes & accessories"},
        {points:200, q:"Theme color?", a:"Metallic Silver"},
        {points:300, q:"Diego’s preferred look?", a:"Silver/Metallic"},
        {points:400, q:"Content type?", a:"Beyblade, accessories, podcast"},
        {points:500, q:"Team name?", a:"Ashen Dragoon"}
    ]
};

const board = document.getElementById("board");

function buildBoard() {
    categories.forEach(cat => {
        let div = document.createElement("div");
        div.className = "category";
        div.textContent = cat;
        board.appendChild(div);
    });
    categories.forEach(cat => {
        questions[cat].forEach((item, i) => {
            let cell = document.createElement("div");
            cell.className = "cell";
            cell.textContent = item.points;
            cell.onclick = () => openQuestion(cat, i, cell);
            board.appendChild(cell);
        });
    });
}

function openQuestion(cat, index, cell) {
    document.getElementById("question").textContent = questions[cat][index].q;
    document.getElementById("answer").textContent = questions[cat][index].a;
    document.getElementById("modal").classList.remove("hidden");
    cell.classList.add("used");
}

function closeModal() {
    document.getElementById("modal").classList.add("hidden");
}

buildBoard();

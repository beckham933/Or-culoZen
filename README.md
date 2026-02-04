<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<title>Oráculo do Tarô</title>
<link href="https://fonts.googleapis.com/css2?family=Cinzel&family=Montserrat&display=swap" rel="stylesheet">

<style>
body {
    margin: 0;
    font-family: 'Montserrat', sans-serif;
    background: radial-gradient(circle at top, #2b1055, #000);
    color: #fff;
}

header {
    text-align: center;
    padding: 40px 20px;
}

header h1 {
    font-family: 'Cinzel', serif;
    font-size: 3em;
    color: #f5d76e;
}

nav {
    display: flex;
    justify-content: center;
    gap: 30px;
    margin-top: 20px;
}

nav a {
    color: #fff;
    text-decoration: none;
    font-weight: bold;
}

section {
    padding: 60px 20px;
    max-width: 900px;
    margin: auto;
}

.card {
    background: rgba(255,255,255,0.08);
    border-radius: 15px;
    padding: 30px;
    box-shadow: 0 0 20px rgba(245,215,110,0.3);
}

button {
    background: #f5d76e;
    border: none;
    padding: 15px 30px;
    border-radius: 30px;
    font-size: 1em;
    cursor: pointer;
    margin-top: 20px;
}

button:hover {
    background: #ffec99;
}

#resultado {
    margin-top: 30px;
    text-align: center;
}

table {
    width: 100%;
    border-collapse: collapse;
    margin-top: 30px;
}

th, td {
    border: 1px solid rgba(255,255,255,0.2);
    padding: 15px;
    text-align: center;
}

th {
    background: rgba(245,215,110,0.2);
    color: #f5d76e;
}

footer {
    text-align: center;
    padding: 30px;
    font-size: 0.9em;
    opacity: 0.7;
}
</style>
</head>

<body>

<header>
    <h1>🔮 Oráculo do Tarô</h1>
    <nav>
        <a href="#sobre">Sobre</a>
        <a href="#tiragem">Tiragem</a>
        <a href="#valores">Valores</a>
        <a href="#baralho">Baralho</a>
    </nav>
</header>

<section id="sobre">
    <div class="card">
        <h2>O que é o Tarô?</h2>
        <p>
            O Tarô é uma ferramenta ancestral de autoconhecimento e orientação espiritual.
            Cada carta representa arquétipos, desafios e caminhos possíveis.
        </p>
    </div>
</section>

<section id="tiragem">
    <div class="card">
        <h2>Tiragem de 1 Carta</h2>
        <p>Concentre-se em sua pergunta e clique no botão.</p>
        <button onclick="tirarCarta()">Tirar Carta</button>

        <div id="resultado"></div>
    </div>
</section>

<section id="valores">
    <div class="card">
        <h2>Tabela de Valores</h2>
        <p>Consultas acessíveis, com foco em clareza e orientação espiritual.</p>

        <table>
            <tr>
                <th>Consulta</th>
                <th>Descrição</th>
                <th>Valor</th>
            </tr>
            <tr>
                <td>1 Pergunta</td>
                <td>Resposta objetiva para uma questão específica</td>
                <td>R$ 5,00</td>
            </tr>
            <tr>
                <td>3 Perguntas</td>
                <td>Análise mais profunda de uma situação</td>
                <td>R$ 12,00</td>
            </tr>
            <tr>
                <td>5 Perguntas</td>
                <td>Leitura detalhada e orientativa</td>
                <td>R$ 20,00</td>
            </tr>
            <tr>
                <td>Tiragem Completa</td>
                <td>Passado, presente, futuro e conselho espiritual</td>
                <td>R$ 30,00</td>
            </tr>
        </table>
    </div>
</section>

<section id="baralho">
    <div class="card">
        <h2>Arcanos Maiores</h2>
        <ul>
            <li>O Louco</li>
            <li>O Mago</li>
            <li>A Sacerdotisa</li>
            <li>A Imperatriz</li>
            <li>O Imperador</li>
            <li>O Hierofante</li>
            <li>Os Enamorados</li>
            <li>O Carro</li>
            <li>A Força</li>
            <li>O Eremita</li>
            <li>A Roda da Fortuna</li>
            <li>A Justiça</li>
            <li>O Enforcado</li>
            <li>A Morte</li>
            <li>A Temperança</li>
            <li>O Diabo</li>
            <li>A Torre</li>
            <li>A Estrela</li>
            <li>A Lua</li>
            <li>O Sol</li>
            <li>O Julgamento</li>
            <li>O Mundo</li>
        </ul>
    </div>
</section>

<footer>
    ✨ Que as cartas revelem o que você está pronto para enxergar ✨
</footer>

<script>
const cartas = [
    { nome: "O Louco", significado: "Novos começos, liberdade e espontaneidade." },
    { nome: "O Mago", significado: "Poder pessoal, ação e manifestação." },
    { nome: "A Sacerdotisa", significado: "Intuição, mistério e sabedoria interior." },
    { nome: "A Imperatriz", significado: "Criatividade, fertilidade e abundância." },
    { nome: "O Imperador", significado: "Estrutura, liderança e estabilidade." },
    { nome: "A Morte", significado: "Fim de ciclos e transformação profunda." },
    { nome: "A Estrela", significado: "Esperança, cura e renovação." },
    { nome: "O Sol", significado: "Alegria, sucesso e clareza." },
    { nome: "O Mundo", significado: "Conclusão, realização e plenitude." }
];

function tirarCarta() {
    const carta = cartas[Math.floor(Math.random() * cartas.length)];
    document.getElementById("resultado").innerHTML = `
        <h3>${carta.nome}</h3>
        <p>${carta.significado}</p>
    `;
}
</script>

</body>
</html>

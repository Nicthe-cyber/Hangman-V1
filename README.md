# Hangman-V1
Game
<!DOCTYPE html>
<html lang="de">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Hangman 2 Spieler</title>
<style>
body{
    font-family:Arial,sans-serif;
    background:#1e1e1e;
    color:white;
    text-align:center;
    padding:20px;
}
.screen{
    max-width:700px;
    margin:auto;
}
input{
    padding:10px;
    font-size:20px;
    width:250px;
}
button{
    padding:10px 20px;
    font-size:18px;
    margin:5px;
    cursor:pointer;
}
#word{
    font-size:40px;
    letter-spacing:10px;
    margin:20px;
}
#letters button{
    width:50px;
    height:50px;
    margin:3px;
}
#hangman{
    font-size:120px;
    margin:20px;
}
.win{
    animation: win 0.5s infinite alternate;
}
@keyframes win{
    from{
        transform:scale(1);
        color:gold;
    }
    to{
        transform:scale(1.2);
        color:lime;
    }
}
</style>
</head>
<body>
<div id="setup" class="screen">
    <h1>🎮 Hangman</h1>
    <p>Spieler 1 gibt ein Wort ein:</p>
    <input
        id="secretWord"
        type="password"
        placeholder="Nur Buchstaben"
        oninput="this.value=this.value.replace(/[^a-zA-ZäöüÄÖÜß]/g,'')">
    <br><br>
    <button onclick="startGame()">
        Spiel starten
    </button>
</div>
<div id="game" class="screen" style="display:none;">
    <h1>🔤 Hangman</h1>
    <div id="hangman">🙂</div>
    <div id="word"></div>
    <p>Fehler: <span id="mistakes">0</span> / 6</p>
    <div id="letters"></div>
</div>
<script>
let secret = "";
let guessed = [];
let mistakes = 0;
const faces = [
    "🙂",
    "😐",
    "😟",
    "😨",
    "😰",
    "😭",
    "💀"
];
function startGame(){
    secret = document
        .getElementById("secretWord")
        .value
        .toUpperCase()
        .trim();
    // Nur Buchstaben erlauben
    if(!/^[A-ZÄÖÜß]+$/i.test(secret)){
        alert("Nur Buchstaben sind erlaubt! Keine Zahlen, Leerzeichen oder Sonderzeichen.");
        return;
    }
    document.getElementById("setup").style.display = "none";
    document.getElementById("game").style.display = "block";
    createKeyboard();
    updateWord();
}
function updateWord(){
    let output = "";
    for(let char of secret){
        if(guessed.includes(char)){
            output += char + " ";
        }else{
            output += "_ ";
        }
    }
    document.getElementById("word").textContent = output;
    checkWin();
}
function createKeyboard(){
    const lettersDiv =
        document.getElementById("letters");
    lettersDiv.innerHTML = "";
    for(let i = 65; i <= 90; i++){
        const letter =
            String.fromCharCode(i);
        const btn =
            document.createElement("button");
        btn.textContent = letter;
        btn.onclick = function(){
            btn.disabled = true;
            guess(letter);
        };
        lettersDiv.appendChild(btn);
    }
}
function guess(letter){
    if(secret.includes(letter)){
        guessed.push(letter);
    }else{
        mistakes++;
        document.getElementById("mistakes")
            .textContent = mistakes;
        document.getElementById("hangman")
            .textContent = faces[mistakes];
        if(mistakes >= 6){
            setTimeout(() => {
                alert(
                    "💀 Verloren!\n\nDas Wort war: " +
                    secret
                );
                location.reload();
            },300);
        }
    }
    updateWord();
}
function checkWin(){
    let won = true;
    for(let char of secret){
        if(!guessed.includes(char)){
            won = false;
            break;
        }
    }
    if(won){
        const hangman =
            document.getElementById("hangman");
        hangman.textContent = "🏆";
        hangman.classList.add("win");
        setTimeout(() => {
            alert("🎉 GEWONNEN! 🎉");
            location.reload();
        },2000);
    }
}
</script>
</body>
</html>


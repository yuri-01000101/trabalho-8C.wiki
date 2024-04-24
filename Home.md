<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Multiple Choice Questions</title>
<style>
    body {
        background-color: black;
        color: white;
    }
    .correct { color: lime; }
</style>
</head>
<body>
<h1>ENTREVISTA SOBRE AS REDES SOCIAIS 8-C</h1>
<form>
    <h3>Questão 1: quantas horas você passa nas redes sociais?</h3>
    <label><input type="radio" name="q1" value="a"> a) 1h</label><br>
    <label><input type="radio" name="q1" value="b"> b) 2h</label><br>
    <label><input type="radio" name="q1" value="c"> c) 10h</label><br>
    <label><input type="radio" name="q1" value="d"> d) 20h ou mais</label><br><br>

    <h3>Questão 2: quais redes sociais você costuma usar</h3>
    <label><input type="radio" name="q2" value="a"> a) instagram</label><br>
    <label><input type="radio" name="q1" value="b"> b) tik tok</label><br>
    <label><input type="radio" name="q2" value="c"> c) you tube</label><br>
    <label><input type="radio" name="q2" value="d"> d) facebook</label><br><br>

    <h3>Questão 3: você tem alguam dependência nas suas redes sociais</h3>
    <label><input type="radio" name="q3" value="a"> a) nunca</label><br>
    <label><input type="radio" name="q3" value="b"> b) sim</label><br>
    <label><input type="radio" name="q3" value="c"> c) não uso redes sociais</label><br>
    <label><input type="radio" name="q3" value="d"> d) não</label><br><br>

    <h3>Questão 4: você ja conheceu alguem na internet</h3>
    <label><input type="radio" name="q4" value="a"> a) sim</label><br>
    <label><input type="radio" name="q4" value="b"> b) não</label><br>
    <label><input type="radio" name="q4" value="c"> c) nunca tive interesse</label><br>
    <label><input type="radio" name="q4" value="d"> d) não gosto desse tipo de coisa</label><br><br>

    <h3>Questão 5: quais tipos de atividades você costuma fazer nas redes sociais</h3>
    <label><input type="radio" name="q5" value="a"> a) trabalho</label><br>
    <label><input type="radio" name="q5" value="b"> b) estudos</label><br>
    <label><input type="radio" name="q5" value="c"> c) jogos</label><br>
    <label><input type="radio" name="q5" value="d"> d) neuma das alternativas<label><br><br>

    <input type="" value="">
</form>
<script>
    const labels = document.querySelectorAll('label');
    labels.forEach(label => {
        label.addEventListener('click', () => {
            labels.forEach(label => {
                label.classList.remove('correct');
            });
            label.classList.add('correct');
        });
    });
</script>
</body>
</html>
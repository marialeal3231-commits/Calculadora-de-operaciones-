const beep = document.getElementById("beep");

function realizarOperacion(num1, num2, operacion) {

    if (operacion === "suma") {
        return num1 + num2;

    } else if (operacion === "resta") {
        return num1 - num2;

    } else if (operacion === "multiplicacion") {
        return num1 * num2;

    } else if (operacion === "division") {
        if (num2 === 0) {
            return "Error: No se puede dividir entre cero";
        }
        return num1 / num2;

    } else {
        return "Error: operación inválida";
    }
}

function leerNumeros() {
    let n1 = parseFloat(document.getElementById("num1").value);
    let n2 = parseFloat(document.getElementById("num2").value);

    if (isNaN(n1) || isNaN(n2)) {
        return null;
    }

    return { n1, n2 };
}

function sumar() {
    beep.play();
    let nums = leerNumeros();
    if (!nums) return mostrar("Error: llena ambos campos");
    mostrar(realizarOperacion(nums.n1, nums.n2, "suma"));
}

function restar() {
    beep.play();
    let nums = leerNumeros();
    if (!nums) return mostrar("Error: llena ambos campos");
    mostrar(realizarOperacion(nums.n1, nums.n2, "resta"));
}

function multiplicar() {
    beep.play();
    let nums = leerNumeros();
    if (!nums) return mostrar("Error: llena ambos campos");
    mostrar(realizarOperacion(nums.n1, nums.n2, "multiplicacion"));
}

function dividir() {
    beep.play();
    let nums = leerNumeros();
    if (!nums) return mostrar("Error: llena ambos campos");
    mostrar(realizarOperacion(nums.n1, nums.n2, "division"));
}

function limpiar() {
    beep.play();
    document.getElementById("num1").value = "";
    document.getElementById("num2").value = "";
    mostrar("Resultado:");
}

function mostrar(texto) {
    document.getElementById("resultado").innerText = "Resultado: " + texto;
}

let continuar = true;

while (continuar) {
    let op = prompt("Escribe una operación (suma, resta, multiplicacion, division) o 'salir' para terminar:");

    if (op === "salir") {
        alert("¡Gracias por usar la calculadora! Hasta luego.");
        continuar = false;
        break;
    }

    let n1 = parseFloat(prompt("Ingresa el primer número:"));
    let n2 = parseFloat(prompt("Ingresa el segundo número:"));

    let resultado = realizarOperacion(n1, n2, op);
    alert("Resultado: " + resultado);
}

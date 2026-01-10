const partido = new Date("2026-01-10T19:00:00"); // Ejemplo: 10 de enero 7:00 PM
const ahora = new Date();

if(ahora >= partido){
    document.getElementById("formPolla").style.display = "block"; // Muestra formulario
} else {
    document.getElementById("formPolla").style.display = "none"; // Oculta formulario
}

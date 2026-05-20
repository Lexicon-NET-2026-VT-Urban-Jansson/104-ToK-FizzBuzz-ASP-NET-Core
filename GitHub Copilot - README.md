README - Snabbguide: Hot Reload för Razor Pages (kort)
===================================================

Syfte
-----
Kort referens för att snabbt komma igång med Hot Reload i en Razor Pages-app (.NET 10) och enkla felsökningssteg.

Snabbstart
----------
1. Starta appen med F5 (eller Ctrl+F5).
2. Se till att Hot Reload-ikonen (flamman) är aktiverad i Visual Studio och att "Hot Reload on File Save" är ibockad.
3. Öppna en .cshtml (t.ex. Pages/Index.cshtml), gör en tydlig ändring (lägg till text) och spara (Ctrl+S).
4. Byt till webbläsaren och gör en hård uppdatering (Ctrl+F5) om du inte ser ändringen direkt.

Felsökning (om ingenting händer)
--------------------------------
- Kontrollera att appen verkligen körs (F5/Ctrl+F5).
- Öppna Output (View → Output) och välj i dropdownen "Hot Reload" för loggar när du sparar.
- Testa att byta run-profil (IIS Express ↔ din projektprofil/Kestrel).
- Prova extern watcher: i PowerShell i projektmappen kör
  dotnet watch run
  och gör samma ändring i .cshtml.
- Aktivera Razor runtime compilation (endast i utveckling) om .cshtml-ändringar inte reflekteras:
  - Lägg till paketet: Microsoft.AspNetCore.Mvc.Razor.RuntimeCompilation
  - I Program.cs (eller där du registrerar Razor Pages):
    var mvc = builder.Services.AddRazorPages();
    if (builder.Environment.IsDevelopment())
    {
        mvc.AddRazorRuntimeCompilation();
    }
  - Observera: använd bara i utvecklingsmiljö.
- Vissa ändringar kräver rebuild: ändringar av modellsignaturer, nya properties i cshtml.cs eller större strukturella ändringar.

Ytterligare tips
---------------
- Web Live Preview är en separat extension i Visual Studio — installera den via Extensions → Manage Extensions om du vill ha in-IDE förhandsvisning.
- Använd webbläsarens DevTools för att experimentera med CSS/HTML och kopiera ändringarna tillbaka till dina Razor-filer.
- Spara denna README eller konversationen extern om du vill behålla stegen långsiktigt.

Vill du att jag lägger till runtime compilation i projektet nu?

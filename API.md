# Funkcje autorskiego API 
* Wykonywanie funkcji Py z pozycji JS 
`exec_py(function_name, ...args).then()` ✅ <br>
*Przykład*:
`exec_py('multiply', 3, 4).then(result => {
    alert(result);
});`
* Wykonanie funkcji JS z pozycji Py
`exec_js(function_name)` ❌ 

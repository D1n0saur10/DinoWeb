# 🦕 ꧁𓊈Recon Pasivo𓊉꧂

**`⃤⃞⃟⃤`** Herramientas de Reconocimiento Pasivo.
```bash
https://bgp.he.net
https://stat.ripe.net
https://search.onyphe.io
https://www.nerdydata.com
https://hunter.how
https://otx.alienvault.com
https://www.zoomeye.ai
https://web.archive.org
https://urlscan.io
https://en.fofa.info
https://www.shodan.io
https://inteltechniques.com/tools/Search.html
dnsarchive.net
dnsdumpster.com
bigdomaindata.com
viewdns.info
https://www.virustotal.com/vtapi/v2/domain/report?apikey=YOUR_API_KEY&domain=example.com <<< subdominios
crt.sh
subfinder
dig objetivo.com A +short && dig objetivo.com CNAME +short && dig objetivo.com TXT +short && dig objetivo.com NS +short
```
**`⃤⃞⃟⃤`** Google Dorks.
```bash
# Archivos
site:target (filetype:doc OR filetype:pdf OR filetype:xls OR filetype:txt OR filetype:ps OR filetype:rtf OR filetype:odt OR filetype:sxw OR filetype:psw OR filetype:ppt OR filetype:pps OR filetype:xml OR filetype:php OR filetype:sql)
--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
# Texto en documentos.
site:target.com (intext:"confidential salary" OR intext:"approved budget" OR intext:"payroll spreadsheet" OR intext:"executive compensation" OR intext:"financial forecast" OR intext:"fiscal budget" OR intext:"employee payroll" OR intext:"revenue projections" OR intext:"password" OR intext:"API key" OR intext:"access token" OR intext:"backup" OR intext:"internal config" OR intext:"confidential document" OR intext:"publicly exposed" OR intext:"misconfiguration" OR intext:"data leak" OR intext:"leaked credentials")
# Version en espanol.
site:target.com (intext:"salario confidencial" OR intext:"presupuesto aprobado" OR intext:"hoja de cálculo de nómina" OR intext:"compensación ejecutiva" OR intext:"pronóstico financiero" OR intext:"presupuesto fiscal" OR intext:"nómina de empleados" OR intext:"proyecciones de ingresos" OR intext:"contraseña" OR intext:"clave API" OR intext:"token de acceso" OR intext:"backup" OR intext:"configuración interna" OR intext:"archivo confidencial" OR intext:"documento interno" OR intext:"expuesto públicamente" OR intext:"error de configuración" OR intext:"filtración de datos")
-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
# Parametros comunes.
site:target.com inurl:"?" (inurl:"id=" OR inurl:"user=" OR inurl:"uid=" OR inurl:"pid=" OR inurl:"fid=" OR inurl:"page=" OR inurl:"pagina=" OR inurl:"view=" OR inurl:"vista=" OR inurl:"file=" OR inurl:"archivo=" OR inurl:"doc=" OR inurl:"documento=" OR inurl:"path=" OR inurl:"ruta=" OR inurl:"action=" OR inurl:"accion=" OR inurl:"cmd=" OR inurl:"comando=" OR inurl:"exec=" OR inurl:"ejecutar=" OR inurl:"token=" OR inurl:"sesion=" OR inurl:"session=" OR inurl:"login=" OR inurl:"admin=" OR inurl:"search=" OR inurl:"busqueda=" OR inurl:"q=" OR inurl:"redirect=" OR inurl:"redirigir=" OR inurl:"callback=" OR inurl:"retorno=" OR inurl:"api_key=" OR inurl:"clave_api=" OR inurl:"debug=" OR inurl:"depuracion=") (intext:"error" OR intext:"advertencia" OR intext:"sql" OR intext:"mysql" OR intext:"sintaxis" OR intext:"contraseña" OR intext:"password" OR intext:"usuario" OR intext:"username" OR intext:"secreto" OR intext:"secret" OR intext:"explotar" OR intext:"vulnerabilidad" OR intext:"inyección" OR intext:"injection" OR intext:"fallo" OR intext:"fallo de seguridad" OR intext:"warning" OR intext:"database") -inurl:logout -inurl:admin -inurl:cuenta -inurl:acceso -inurl:api -inurl:static -inurl:assets -inurl:img -inurl:css -inurl:js
---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
# Index.
site:target intitle:"index of"
----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
# Nombre exacto en diferentes paginas.
site:pastebin.com "target"
site:github.com "target"
site:controlc.com "target"
site:gitlab.com "target"
site:gist.github.com "target"
site:bitbucket.org "target"
site:gitea.com "target"
site:raw.githubusercontent.com "target"
site:sourceforge.net "target"
------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
# Errores comunes.
site:target.com intext:"error" OR intext:"warning" OR intext:"exception" OR intext:"traceback" OR intext:"syntax error" OR intext:"database error" OR intext:"django error" OR intext:"laravel error" OR intext:"Whoops! There was an error" OR intext:"Directory Listing of /" OR intext:".phpdebugbarr" OR intext:"APPPATH/" OR intext:"you have an error in your sql" OR intext:"PHP DebugBar | Open" OR intext:"Swagger-ui" OR intext:"php error" OR intext:"node error" OR intext:"template error" OR intext:"csrf token mismatch" OR intext:"500 internal server error" OR intext:"404 not found" OR intext:"debug mode" OR intext:"depuracion activada" OR intext:"sql syntax error" OR intext:"mysql error" OR intext:"access denied" OR intext:"permission denied" -inurl:logout -inurl:admin -inurl:cuenta -inurl:acceso -inurl:api -inurl:static -inurl:assets
```
**`⃤⃞⃟⃤`** Codigo Fuente de la Pagina.
```bash
* Robots.txt
* Comentarios – <!-- … --> "<--"
* Inputs ocultos – <input type="hidden" name="…" value="…"> display:none / visibility:hidden
* Metadatos – <meta name="...">
* Encabezado – contenido dentro de <head>
* Enlaces absolutos – http:// / https:// en href, src
* Enlaces relativos – /admin/, /login/, /api/
* Scripts/Librerías – <script src="…">, <link rel="stylesheet" href="…">
* Formularios – <form action="…"> y nombres de campos
* Recursos externos – URLs a CDNs o servicios de analytics
* Tokens/Claves – JWT, API‑key, etc
* Endpoints API – rutas como /api/v1/, api/docs, etc.
* Mensajes de depuración – textos “debug”, trazas de error
* Correos – mailto: o direcciones escritas en el HTML
* Indicadores de CMS – prefijos wp-, joomla-, drupal- en rutas
* Archivos de configuración – referencias a .env, config.php
* Plantillas – sintaxis {% … %}, {{ … }}, <!-- #include … -->
```
**`⃤⃞⃟⃤`** Archivos Javascript.
```bash
* Exposicion de informacion sensible
* Rutas
* Api keys
* Control de acceso
-----------------------------------------------------------------------
# Un ejemplo para extraer data de un js usando la console.
(() => {
  document.getElementById("__ui_ext__")?.remove();
  const html = document.documentElement.innerHTML;
  const set = new Map();
  const add = (v, t) => {
    v = v.trim().replace(/^["'`(]+|["'`)\],;]+$/g, "");
    if (v && !set.has(v)) set.set(v, { v, t });
  };

  const reURL = /https?:\/\/(?:[a-zA-Z0-9.-]+(?::[a-zA-Z0-9.-]+)?@)?(?:[a-zA-Z0-9-]+\.)+[a-zA-Z]{2,}(?::\d{1,5})?(?:\/[^\s"'<>()[\]{}\\]*)?/gi;
  const reEmail = /[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}/g;
  const reIP = /(?<![a-zA-Z0-9._-vV])(?:25[0-5]|2[0-4]\d|1?\d{1,2})(?:\.(?:25[0-5]|2[0-4]\d|1?\d{1,2})){3}(?![a-zA-Z0-9._-])/g;
  const reSub = /\b(?:[a-zA-Z0-9](?:[a-zA-Z0-9-]{0,61}[a-zA-Z0-9])?\.)+(?:com|net|org|io|dev|app|co|me|info|biz|edu|gov|ai|cloud|api|tech|xyz|site|online|store|pro|uk|es|mx|ar|cl|br|de|fr|ca|jp|ru|cn)(?![a-zA-Z0-9.-])\b/gi;
  const reEnd = /["'`]((?:\/[a-zA-Z0-9_.-]+){1,8}\/?(?:\?[^\s"'`<>]*)?)\1/g;

  (html.match(reURL) || []).forEach((m) => {
    add(m, "URL");
    try { add(new URL(m).hostname, "Sub"); } catch {}
  });
  (html.match(reEmail) || []).forEach((m) => add(m, "Email"));
  (html.match(reIP) || []).forEach((m) => add(m, "IP"));
  (html.match(reSub) || []).forEach((m) => add(m, "Sub"));
  for (const m of html.matchAll(reEnd)) add(m[1], "End");

  const items = [...set.values()];
  const box = document.createElement("div");
  box.id = "__ui_ext__";
  box.style.cssText = "position:fixed;top:16px;right:16px;width:480px;max-width:92vw;max-height:80vh;z-index:2147483647;background:#111;color:#eee;border:1px solid #333;border-radius:8px;padding:12px;font-family:system-ui,sans-serif;box-shadow:0 10px 30px rgba(0,0,0,.6);display:flex;flex-direction:column;gap:8px;";

  box.innerHTML = `
    <div style="display:flex;gap:6px;align-items:center;">
      <input id="__q" placeholder="Filtrar..." style="flex:1;padding:6px 8px;border-radius:5px;border:1px solid #333;background:#1c1c1c;color:#fff;">
      <select id="__t" style="padding:6px;border-radius:5px;border:1px solid #333;background:#1c1c1c;color:#fff;">
        <option value="ALL">Todos</option><option value="URL">URL</option><option value="End">Endpoint</option><option value="Sub">Subdominio</option><option value="Email">Email</option><option value="IP">IP</option>
      </select>
      <button id="__cp" style="padding:6px 8px;border-radius:5px;border:0;background:#2563eb;color:#fff;cursor:pointer;">Copiar</button>
      <button id="__x" style="padding:6px 8px;border-radius:5px;border:0;background:#333;color:#fff;cursor:pointer;">✕</button>
    </div>
    <div id="__c" style="font-size:12px;color:#aaa;"></div>
    <div id="__l" style="overflow:auto;display:flex;flex-direction:column;gap:4px;font-family:monospace;font-size:12px;"></div>
  `;
  document.body.appendChild(box);

  const q = box.querySelector("#__q"), t = box.querySelector("#__t"), l = box.querySelector("#__l"), c = box.querySelector("#__c");
  const getRows = () => items.filter((x) => (t.value === "ALL" || x.t === t.value) && (!q.value.trim() || x.v.toLowerCase().includes(q.value.trim().toLowerCase()) || x.t.toLowerCase().includes(q.value.trim().toLowerCase())));
  const draw = () => {
    const rows = getRows();
    c.textContent = `${rows.length} / ${items.length}`;
    l.innerHTML = "";
    rows.forEach((x) => {
      const r = document.createElement("div");
      r.style.cssText = "display:flex;justify-content:space-between;gap:8px;padding:5px 7px;background:#1b1b1b;border-radius:4px;word-break:break-all;";
      const s = document.createElement("span"); s.textContent = x.v;
      const b = document.createElement("span"); b.textContent = x.t; b.style.cssText = "color:#93c5fd;flex-shrink:0;";
      r.append(s, b); l.appendChild(r);
    });
  };
  box.querySelector("#__cp").onclick = () => navigator.clipboard.writeText(getRows().map((x) => x.v).join("\n"));
  box.querySelector("#__x").onclick = () => box.remove();
  q.oninput = t.onchange = draw;
  draw();
})();
```
# 🦕 ꧁𓊈Recon Activo𓊉꧂
**`⃤⃞⃟⃤`** Provocar Errores Usando Caracteres o Cambiar el Metodo.
```bash
%00 %0A %0D ' " \ / ? & = ļᾨ - ; : , [ ] { } ( ) < > | * $ ~
------------------------------------------------------------
OPTIONS
TRACE
RANDOM
```
**`⃤⃞⃟⃤`** Escaneo de Puertos.
```bash
# Escaneo lento a todos los puertos.
nmap -sS -Pn -T2 --max-retries 1 --scan-delay 250ms -p- --script http-title target
# El mismo escaneo + version en puertos especificos.
nmap -sS -Pn -T2 --max-retries 1 --scan-delay 250ms -p 80,443,8080,8443 -sV --version-intensity 1 --script http-title objetivo
```
**`⃤⃞⃟⃤`** FFuf y Gobuster.
```bash
# Sintaxis para Directorios.
ffuf -w wordlist.txt -H "User-agent:Mozilla/5.0" -u http://127.0.0.1/FUZZ -t 10 -rate 5
-------------------------------------------------------------------------------------------
# Para Archivos con Extensiones.
ffuf -w wordlist.txt -H "User-agent:Mozilla/5.0" -u http://127.0.0.1/indexFUZZ -t 10 -rate 5 -e .php,.zip,.json,.txt
------------------------------------------------------------------------------------------------------------
# Para Nombres de Parametros "GET".
ffuf -w wordlist.txt -H "User-agent:Mozilla/5.0" -u http://127.0.0.1/?FUZZ.php -t 10 -rate 5
------------------------------------------------------------------------------------------------------------
# Para "POST"
ffuf -w wordlist.txt -H "User-agent:Mozilla/5.0" -u http://127.0.0.1/index.php -X POST -d "FUZZ=1" -H "Content-Type: application/x-www-form-urlencoded" -t 10 -rate 5
-------------------------------------------------------------------------------------------------------------------------------------------------------------
# Para Subdominios.
gobuster vhost -u http://127.0.0.1 -w wordlist.txt -t 1 --delay 1s --append-domain -a "User-agent:"
```

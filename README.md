# Pixelgamer
<!doctype html>
<html lang="es">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<meta name="theme-color" content="#17112b">
<title>Videojuegos: más que entretenimiento</title>
<style>
:root{--bg:#100d1c;--panel:#1b1630;--panel2:#241c3d;--purple:#a78bfa;--pink:#e879f9;--cyan:#67e8f9;--text:#f4f0ff;--muted:#c4bdd8;--line:#40345e}
*{box-sizing:border-box}html{scroll-behavior:smooth}body{margin:0;background:radial-gradient(circle at 80% 0%,#342052 0,transparent 34%),var(--bg);color:var(--text);font:16px/1.65 system-ui,-apple-system,Segoe UI,Roboto,sans-serif}
a{color:var(--cyan);text-decoration:none}a:hover{text-decoration:underline}.wrap{width:min(1080px,92%);margin:auto}
header{position:sticky;top:0;z-index:5;background:#100d1ceF;backdrop-filter:blur(12px);border-bottom:1px solid var(--line)}
.nav{display:flex;align-items:center;justify-content:space-between;gap:12px;padding:12px 0}.brand{font-weight:850;letter-spacing:.3px}.brand span{color:var(--pink)}.navlinks{display:flex;gap:14px;overflow:auto;white-space:nowrap;font-size:.9rem}.navlinks a{color:var(--muted)}
.hero{padding:70px 0 46px;display:grid;grid-template-columns:1.35fr .8fr;gap:30px;align-items:center}.eyebrow{color:var(--cyan);font-weight:750;text-transform:uppercase;letter-spacing:2px;font-size:.76rem}
h1{font-size:clamp(2.5rem,7vw,5rem);line-height:1.02;margin:12px 0 18px;letter-spacing:-2px}.gradient{background:linear-gradient(90deg,var(--purple),var(--pink),var(--cyan));-webkit-background-clip:text;background-clip:text;color:transparent}
.lead{font-size:1.15rem;color:var(--muted);max-width:650px}.hero-art{border:1px solid var(--line);border-radius:28px;padding:22px;background:linear-gradient(145deg,#2b2050,#171329);box-shadow:0 20px 60px #0006;text-align:center}
.pixel{font-size:5.5rem;line-height:1.25;filter:drop-shadow(0 0 18px #a78bfa88)}.hero-art p{color:var(--muted);margin:8px 0 0}
.btn{display:inline-block;background:linear-gradient(100deg,#8b5cf6,#c084fc);color:#160d28;font-weight:800;padding:11px 18px;border-radius:12px;margin:12px 8px 0 0;border:0;cursor:pointer}.btn.secondary{background:#30264a;color:var(--text);border:1px solid var(--line)}
.progress-wrap{height:5px;background:#30264a}.progress{height:5px;width:0;background:linear-gradient(90deg,var(--purple),var(--cyan));transition:width .2s}
section{padding:36px 0;scroll-margin-top:85px}.section-head{display:flex;align-items:center;gap:12px;margin-bottom:16px}.num{display:grid;place-items:center;width:38px;height:38px;border-radius:12px;background:#33264f;color:var(--cyan);font-weight:900}.section-head h2{font-size:clamp(1.45rem,4vw,2rem);margin:0}.card{background:linear-gradient(145deg,#211a38,#191429);border:1px solid var(--line);border-radius:20px;padding:22px;margin:12px 0}.card p:last-child{margin-bottom:0}.muted{color:var(--muted)}.grid{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:14px}.tag{display:inline-block;border:1px solid #574477;background:#2b2144;color:#e9d5ff;padding:3px 9px;border-radius:999px;font-size:.82rem;margin:3px}
.timeline{border-left:2px solid #7255a8;margin-left:10px;padding-left:20px}.event{position:relative;margin:15px 0}.event:before{content:"";position:absolute;left:-27px;top:8px;width:10px;height:10px;border-radius:50%;background:var(--cyan);box-shadow:0 0 12px var(--cyan)}.event strong{color:#ddd0ff}
.game{background:linear-gradient(145deg,#241b40,#171329);border:1px solid #594477;border-radius:20px;padding:20px;margin:16px 0}.game h3{margin-top:0}.question{font-weight:750;font-size:1.05rem}.answers{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:9px;margin-top:12px}.answers button,.game button.action{background:#33264f;color:var(--text);border:1px solid #65518b;padding:10px 12px;border-radius:11px;cursor:pointer;font:inherit}.answers button:hover,.game button.action:hover{border-color:var(--cyan)}.feedback{min-height:28px;color:var(--cyan);font-weight:700;margin-top:10px}.memory-grid{display:grid;grid-template-columns:repeat(4,1fr);gap:8px}.memory-card{min-height:74px;background:#302449;border:1px solid #69548d;border-radius:12px;color:var(--text);font-size:1.7rem;cursor:pointer}.memory-card:disabled{opacity:1;background:#45345f}.maze{display:grid;grid-template-columns:repeat(7,36px);gap:3px;justify-content:center;margin:14px auto}.cell{width:36px;height:36px;border-radius:6px;display:grid;place-items:center;background:#312748}.wall{background:#76609b}.player{background:#7c3aed}.goal{background:#0e7490}
.callout{border-left:4px solid var(--pink);padding:10px 15px;background:#241b39;border-radius:0 12px 12px 0;color:#e9ddff}
footer{padding:35px 0 55px;text-align:center;color:var(--muted);border-top:1px solid var(--line)}
@media(max-width:760px){.hero{grid-template-columns:1fr;padding-top:45px}.hero-art{max-width:420px}.grid{grid-template-columns:1fr}.nav{align-items:flex-start;flex-direction:column}.navlinks{width:100%}.answers{grid-template-columns:1fr}.maze{grid-template-columns:repeat(7, min(36px,10vw))}.cell{width:min(36px,10vw);height:min(36px,10vw)}}
</style>
</head>
<body>
<header><div class="wrap nav"><div class="brand">PIXEL<span>·</span>AULA 🎮</div><nav class="navlinks"><a href="#panel">Panel</a><a href="#historia">Historia</a><a href="#beneficios">Beneficios</a><a href="#riesgos">Riesgos</a><a href="#juega">Juega</a></nav></div><div class="progress-wrap"><div class="progress" id="progress"></div></div></header>
<main class="wrap">
<div class="hero">
 <div><div class="eyebrow">Una mirada al mundo gamer</div><h1>VIDEOJUEGOS:<br><span class="gradient">más que entretenimiento</span></h1><p class="lead">Jugamos para divertirnos, pero también podemos aprender, convivir y desarrollar habilidades. La clave está en encontrar el equilibrio.</p><a class="btn" href="#introduccion">Comenzar recorrido ↓</a><a class="btn secondary" href="#juega">Probar actividades</a></div>
 <div class="hero-art"><div class="pixel">👾 🎮 ✦</div><strong>¡Bienvenido/a al siguiente nivel!</strong><p>Explora los temas y prueba los mini juegos al final.</p></div>
</div>

<section id="panel"><div class="section-head"><div class="num">01</div><h2>¿Qué es un panel de exposición?</h2></div><div class="card"><p>Un <strong>panel</strong> es una forma de presentar un tema en la que varias personas comparten sus ideas y conocimientos frente a un público. Cada participante habla desde un punto de vista o subtema, mientras una persona moderadora organiza los turnos y guía la conversación.</p><p>La intención es explicar, escuchar diferentes opiniones y ayudar al público a comprender mejor el tema. No se trata de leer toda la información, sino de conversar con claridad y respeto.</p></div></section>

<section id="introduccion"><div class="section-head"><div class="num">02</div><h2>¿Qué son los videojuegos?</h2></div><div class="card"><p>Los videojuegos son actividades digitales en las que una o varias personas interactúan con imágenes, sonidos y reglas a través de una pantalla. Pueden jugarse en consolas, computadoras, celulares o plataformas en línea.</p><p>Hay videojuegos para pasar el rato, contar historias, resolver problemas, competir o colaborar con otras personas. Como cualquier forma de entretenimiento, pueden disfrutarse más cuando se usan con medida.</p></div></section>

<section id="historia"><div class="section-head"><div class="num">03</div><h2>Historia de los videojuegos</h2></div><div class="card"><div class="timeline">
<div class="event"><strong>Décadas de 1950 y 1960:</strong> aparecen experimentos y juegos sencillos creados en computadoras y laboratorios.</div>
<div class="event"><strong>Década de 1970:</strong> los videojuegos llegan a las máquinas recreativas y comienzan a entrar en los hogares con las primeras consolas.</div>
<div class="event"><strong>Década de 1980:</strong> se vuelven muy populares los juegos de plataformas, aventuras y arcades; nacen personajes y series que se vuelven clásicos.</div>
<div class="event"><strong>Década de 1990:</strong> mejoran los gráficos y el sonido, se expanden los juegos en 3D y las consolas domésticas.</div>
<div class="event"><strong>Décadas de 2000 y 2010:</strong> crecen los juegos en línea, las partidas con amistades y los títulos para celulares.</div>
<div class="event"><strong>Actualidad:</strong> existen mundos en línea, realidad virtual, juegos independientes y competencias profesionales.</div>
</div><p class="muted">La evolución no ocurrió de un día para otro: cada generación aportó nuevas formas de jugar.</p></div></section>

<section id="tipos"><div class="section-head"><div class="num">04</div><h2>Tipos de videojuegos</h2></div><div class="grid">
<div class="card"><span class="tag">⚔️ Acción</span><p>Se enfocan en reflejos, movimiento y superar desafíos.</p></div>
<div class="card"><span class="tag">🧭 Aventura</span><p>Invitan a explorar lugares, seguir historias y resolver situaciones.</p></div>
<div class="card"><span class="tag">⚽ Deportes</span><p>Representan deportes y competencias, como fútbol o carreras.</p></div>
<div class="card"><span class="tag">🧩 Estrategia y rompecabezas</span><p>Requieren planear, tomar decisiones y encontrar soluciones.</p></div>
<div class="card"><span class="tag">🏗️ Simulación y construcción</span><p>Permiten crear, administrar o recrear actividades y espacios.</p></div>
<div class="card"><span class="tag">🤝 Cooperativos</span><p>Varias personas colaboran para alcanzar una meta común.</p></div>
</div></section>

<section id="beneficios"><div class="section-head"><div class="num">05</div><h2>Beneficios de los videojuegos y aprendizaje</h2></div><div class="card"><p>Dependiendo del juego y de cómo se utilice, jugar puede ayudar a practicar distintas habilidades:</p><ul><li><strong>Resolver problemas:</strong> buscar soluciones cuando aparece un reto.</li><li><strong>Memoria y atención:</strong> recordar instrucciones, mapas o elementos importantes.</li><li><strong>Creatividad:</strong> diseñar construcciones, personajes o estrategias.</li><li><strong>Tomar decisiones:</strong> pensar en opciones y anticipar resultados.</li><li><strong>Aprender:</strong> algunos juegos ayudan a practicar idiomas, historia, matemáticas o trabajo con recursos.</li></ul><p class="callout">Los videojuegos pueden apoyar el aprendizaje, pero no sustituyen por sí solos las clases, la lectura ni otras experiencias.</p></div></section>

<section id="amistad"><div class="section-head"><div class="num">06</div><h2>Amistad y trabajo en equipo</h2></div><div class="card"><p>En los juegos cooperativos, cada integrante puede tener una tarea diferente. Para avanzar es importante comunicarse, escuchar, respetar las ideas y apoyarse cuando alguien tiene dificultades.</p><p>También pueden ser una forma de convivir con amistades que están lejos. Sin embargo, es importante recordar que detrás de cada pantalla hay personas: no se vale insultar, acosar ni excluir a los demás.</p></div></section>

<section id="cultura"><div class="section-head"><div class="num">07</div><h2>Cultura gamer y esports</h2></div><div class="card"><p>La <strong>cultura gamer</strong> reúne a personas que disfrutan los videojuegos y comparten sus experiencias mediante comunidades, videos, transmisiones, eventos, música, arte y conversaciones.</p><p>Los <strong>esports</strong> son competencias organizadas de videojuegos. Algunos equipos entrenan, practican estrategias y participan en torneos con reglas, árbitros y público, de manera parecida a otras competencias deportivas.</p></div></section>

<section id="riesgos"><div class="section-head"><div class="num">08</div><h2>Riesgos de jugar demasiado</h2></div><div class="card"><p>Cuando jugar ocupa el tiempo que necesitamos para otras actividades, pueden aparecer dificultades como:</p><ul><li>Dejar tareas o responsabilidades para después.</li><li>Reducir las horas de sueño o descansar mal.</li><li>Pasar menos tiempo con familia y amistades fuera de internet.</li><li>Sentir cansancio o molestias por permanecer mucho tiempo sentado frente a una pantalla.</li><li>Enojarse o frustrarse demasiado cuando no se puede jugar.</li></ul><p>El problema no es jugar, sino perder el control del tiempo y dejar de lado otras partes de la vida.</p></div></section>

<section id="seguridad"><div class="section-head"><div class="num">09</div><h2>Seguridad en internet</h2></div><div class="card"><ul><li>No compartas contraseñas, dirección, escuela, teléfono ni ubicación.</li><li>Usa contraseñas difíciles de adivinar y activa la verificación en dos pasos cuando esté disponible.</li><li>Desconfía de enlaces, premios y descargas que parezcan demasiado buenos para ser verdad.</li><li>Configura la privacidad y limita quién puede enviarte mensajes o agregarte.</li><li>Si alguien te incomoda, bloquea y reporta la cuenta; habla con una persona adulta de confianza.</li><li>Recuerda que no siempre sabemos quién está detrás de un perfil.</li></ul></div></section>

<section id="salud"><div class="section-head"><div class="num">10</div><h2>Salud y equilibrio</h2></div><div class="card"><p>Una buena experiencia con los videojuegos también incluye cuidar nuestro cuerpo y nuestra rutina:</p><ul><li>Organiza el tiempo para cumplir primero con tus responsabilidades.</li><li>Haz pausas para levantarte, estirarte y descansar la vista.</li><li>Procura dormir lo suficiente y evita que las partidas retrasen tu hora de descanso.</li><li>Combina el juego con actividad física, convivencia y otros pasatiempos.</li><li>Elige juegos adecuados para tu edad y revisa sus opciones de privacidad.</li></ul><p class="callout">Jugar de forma responsable significa disfrutar sin descuidar tu salud, tus estudios ni tus relaciones.</p></div></section>

<section id="opinion"><div class="section-head"><div class="num">11</div><h2>Opinión personal</h2></div><div class="card"><p>Considero que los videojuegos no son solamente una pérdida de tiempo, como a veces se piensa. También pueden ser una forma de aprender, convivir y desarrollar habilidades. Sin embargo, depende de cada persona utilizarlos de manera responsable y saber cuándo es momento de hacer una pausa.</p><p class="muted">Puedes adaptar esta opinión para que represente lo que tú realmente piensas.</p></div></section>

<section id="conclusion"><div class="section-head"><div class="num">12</div><h2>Conclusión</h2></div><div class="card"><p>Los videojuegos han cambiado mucho desde sus inicios y hoy forman parte del entretenimiento y la cultura de muchas personas. Pueden aportar beneficios, crear amistades y ofrecer experiencias de aprendizaje, pero también existen riesgos si se juega sin límites o sin cuidar la seguridad. Por eso, lo importante no es dejar de jugar, sino encontrar un equilibrio.</p></div></section>

<section id="cierre"><div class="section-head"><div class="num">13</div><h2>Cierre</h2></div><div class="card"><h3 class="gradient">“El mejor jugador no es quien pasa más horas frente a la pantalla, sino quien sabe disfrutar el juego sin olvidarse de su vida.”</h3><p>Gracias por visitar nuestra página. ¿Qué idea te llevas de este recorrido?</p></div></section>

<section id="juega"><div class="section-head"><div class="num">🎮</div><h2>Zona de actividades</h2></div><p class="muted">¡Pon a prueba lo que aprendiste! Son juegos cortos para participar desde tu celular.</p>
<div class="game" id="quiz"><h3>🧠 Quiz gamer</h3><div class="question" id="qtext"></div><div class="answers" id="qanswers"></div><div class="feedback" id="qfeedback" aria-live="polite"></div><button class="action" id="nextq">Siguiente pregunta</button><p class="muted" id="qscore"></p></div>
<div class="game"><h3>🟣 Mini laberinto</h3><p class="muted">Llega hasta la estrella. Usa las flechas de abajo o las teclas de dirección. ¡No atravieses las paredes!</p><div class="maze" id="maze" aria-label="Laberinto"></div><div style="display:flex;justify-content:center;gap:8px;flex-wrap:wrap"><button class="action" onclick="move(0,-1)">↑</button><button class="action" onclick="move(-1,0)">←</button><button class="action" onclick="move(0,1)">↓</button><button class="action" onclick="move(1,0)">→</button><button class="action" onclick="resetMaze()">Reiniciar</button></div><div class="feedback" id="mazefb" aria-live="polite">¡Encuentra la salida!</div></div>
<div class="game"><h3>🃏 Memorama gamer</h3><p class="muted">Encuentra las parejas de símbolos relacionados con el mundo de los videojuegos.</p><div class="memory-grid" id="memory"></div><div class="feedback" id="memfb" aria-live="polite">Parejas encontradas: 0 de 6</div><button class="action" onclick="newMemory()">Volver a mezclar</button></div>
</section>
</main>
<footer><div class="wrap"><strong>PIXEL·AULA</strong><p>Videojuegos: más que entretenimiento · Material de apoyo para una exposición escolar.</p><p>Contenido educativo en lenguaje sencillo.</p></div></footer>
<script>
const questions=[
["¿Qué es un videojuego?",["Una actividad digital con reglas e interacción","Una red social únicamente"],0],
["¿Qué tipo de juego suele requerir planear y tomar decisiones?",["Estrategia","Solo carreras"],0],
["¿Qué significa jugar de forma equilibrada?",["Dejar de hacer todas las tareas","Combinar el juego con descanso y responsabilidades"],1],
["¿Qué es un esports?",["Una competencia organizada de videojuegos","Un tipo de consola"],0],
["¿Qué dato es mejor NO compartir con desconocidos en línea?",["Tu contraseña y dirección","El nombre de un personaje ficticio"],0],
["¿Cómo puede ayudar un juego cooperativo?",["A practicar comunicación y colaboración","A evitar hablar con el equipo"],0]
];
let qi=0,score=0,answered=false;
function showQ(){answered=false;let q=questions[qi];document.getElementById('qtext').textContent=(qi+1)+". "+q[0];let box=document.getElementById('qanswers');box.innerHTML='';q[1].forEach((a,i)=>{let b=document.createElement('button');b.textContent=a;b.onclick=()=>{if(answered)return;answered=true;let ok=i===q[2];if(ok)score++;document.getElementById('qfeedback').textContent=ok?'¡Correcto! 🎉':'Casi. La respuesta correcta es: '+q[1][q[2]];document.getElementById('qscore').textContent='Aciertos: '+score+' de '+questions.length;[...box.children].forEach((x,j)=>x.disabled=true)};box.appendChild(b)});document.getElementById('qfeedback').textContent='';document.getElementById('qscore').textContent='Pregunta '+(qi+1)+' de '+questions.length}
document.getElementById('nextq').onclick=()=>{if(qi===questions.length-1){qi=0;score=0;showQ();document.getElementById('qfeedback').textContent='¡Nueva ronda!';}else{qi++;showQ()}};showQ();
const map=["#######","#..#..#","#.#.#.#","#...#.#","###...#","#.....#","#######"];
let pos={x:1,y:1},goal={x:5,y:5};
function drawMaze(){let el=document.getElementById('maze');el.innerHTML='';map.forEach((row,y)=>[...row].forEach((v,x)=>{let d=document.createElement('div');d.className='cell'+(v==='#'?' wall':'')+(pos.x===x&&pos.y===y?' player':'')+(goal.x===x&&goal.y===y?' goal':'');d.textContent=pos.x===x&&pos.y===y?'🙂':goal.x===x&&goal.y===y?'⭐':'';el.appendChild(d)}))}
function move(dx,dy){let nx=pos.x+dx,ny=pos.y+dy;if(map[ny]?.[nx]&&map[ny][nx]!== '#'){pos={x:nx,y:ny};if(nx===goal.x&&ny===goal.y)document.getElementById('mazefb').textContent='¡Lo lograste! Encontraste la salida. 🎉';drawMaze()}}
function resetMaze(){pos={x:1,y:1};document.getElementById('mazefb').textContent='¡Encuentra la salida!';drawMaze()}
document.addEventListener('keydown',e=>{let m={ArrowUp:[0,-1],ArrowDown:[0,1],ArrowLeft:[-1,0],ArrowRight:[1,0]};if(m[e.key]){e.preventDefault();move(...m[e.key])}});drawMaze();
const symbols=['🎮','🕹️','⭐','👾','🏆','💎'];let deck=[],picked=[],matches=0,lock=false;
function newMemory(){deck=[...symbols,...symbols].sort(()=>Math.random()-.5);picked=[];matches=0;lock=false;document.getElementById('memory').innerHTML='';deck.forEach((s,i)=>{let b=document.createElement('button');b.className='memory-card';b.textContent='?';b.setAttribute('aria-label','Carta oculta');b.onclick=()=>flip(i,b);document.getElementById('memory').appendChild(b)});document.getElementById('memfb').textContent='Parejas encontradas: 0 de 6'}
function flip(i,b){if(lock||picked.some(p=>p.i===i)||b.disabled)return;b.textContent=deck[i];picked.push({i,b});if(picked.length===2){if(deck[picked[0].i]===deck[picked[1].i]){picked.forEach(p=>p.b.disabled=true);picked=[];matches++;document.getElementById('memfb').textContent='Parejas encontradas: '+matches+' de 6'+(matches===6?' · ¡Completaste el memorama! 🎉':'')}else{lock=true;setTimeout(()=>{picked.forEach(p=>p.b.textContent='?');picked=[];lock=false},750)}}}
newMemory();
window.addEventListener('scroll',()=>{let max=document.documentElement.scrollHeight-innerHeight;document.getElementById('progress').style.width=(max>0?scrollY/max*100:0)+'%'});
</script>
</body></html>
Página para saber sobre videojuegos 

# Explicação do Código "Partículas Explosivas"

Este documento explica detalhadamente cada parte do código HTML/JavaScript que cria partículas que seguem o mouse e explodem ao pressionar a tecla "R".

---

## 1. Estrutura HTML básica
```html
<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<title>Partículas Explosivas</title>
<style>
  body { margin: 0; overflow: hidden; background: #111; }
  canvas { display: block; }
</style>
</head>
<body>
<canvas id="canvas"></canvas>
<script>
```
- `<!DOCTYPE html>`: Declara que o documento é HTML5.
- `<html lang="pt-BR">`: Define idioma do documento.
- `<meta charset="UTF-8">`: Codificação de caracteres.
- `<title>`: Título da aba do navegador.
- `<style>`: CSS interno para estilização.
  - `body { margin: 0; overflow: hidden; background: #111; }`: Remove margens, impede scroll e define fundo escuro.
  - `canvas { display: block; }`: Remove gaps e linhas extras do canvas.
- `<canvas id="canvas"></canvas>`: Área para desenhar partículas.
- `<script>`: Inicia o JavaScript.

---

## 2. Configuração do Canvas
```javascript
const canvas = document.getElementById('canvas');
const ctx = canvas.getContext('2d');
canvas.width = window.innerWidth;
canvas.height = window.innerHeight;
```
- Pega o canvas pelo ID.
- Cria contexto 2D para desenhar.
- Ajusta o canvas para ocupar toda a tela.

---

## 3. Rastreio do mouse
```javascript
const mouse = { x: canvas.width/2, y: canvas.height/2 };
window.addEventListener('mousemove', e => {
  mouse.x = e.clientX;
  mouse.y = e.clientY;
});
```
- `mouse`: Guarda posição atual do mouse.
- Evento `mousemove` atualiza `mouse.x` e `mouse.y` com a posição do cursor.

---

## 4. Classe Particle
```javascript
class Particle {
  constructor(x, y) {
    this.x = x;
    this.y = y;
    this.size = Math.random() * 5 + 2;
    this.color = `hsl(${Math.random()*360}, 100%, 50%)`;
    this.vx = 0;
    this.vy = 0;
    this.exploded = false;
  }
```
- `class Particle`: Define a partícula.
- `constructor`: Inicializa posição, tamanho, cor, velocidade e estado de explosão.

---

## 5. Método update
```javascript
update() {
  if (!this.exploded) {
    this.vx += (mouse.x - this.x) * 0.01;
    this.vy += (mouse.y - this.y) * 0.01;
    this.vx *= 0.9;
    this.vy *= 0.9;
  } else {
    this.vx *= 0.95;
    this.vy *= 0.95;
  }

  this.x += this.vx;
  this.y += this.vy;
}
```
- Atualiza posição da partícula.
- Se não explodiu, segue o mouse suavemente.
- Se explodiu, aplica desaceleração.

---

## 6. Método draw
```javascript
draw() {
  ctx.fillStyle = this.color;
  ctx.beginPath();
  ctx.arc(this.x, this.y, this.size, 0, Math.PI*2);
  ctx.fill();
}
```
- Desenha a partícula como um círculo colorido.

---

## 7. Método explode
```javascript
explode() {
  const angle = Math.random() * Math.PI * 2;
  const force = Math.random() * 10 + 5;
  this.vx = Math.cos(angle) * force;
  this.vy = Math.sin(angle) * force;
  this.exploded = true;
}
```
- Faz a partícula se mover em direção aleatória como uma explosão.

---

## 8. Método reset
```javascript
reset() {
  this.exploded = false;
}
```
- Retorna a partícula para o estado de seguir o mouse.

---

## 9. Criar partículas
```javascript
const particles = [];
for(let i=0; i<50; i++) {
  particles.push(new Particle(Math.random()*canvas.width, Math.random()*canvas.height));
}
```
- Cria 50 partículas com posições aleatórias no canvas.

---

## 10. Função explodeParticles
```javascript
function explodeParticles() {
  particles.forEach(p => p.explode());
  setTimeout(() => {
    particles.forEach(p => p.reset());
  }, 2000);
}
```
- Dispara explosão para todas as partículas.
- Reseta partículas após 2 segundos.

---

## 11. Detectar tecla R
```javascript
window.addEventListener('keydown', e => {
  if(e.key.toLowerCase() === 'r') {
    explodeParticles();
  }
});
```
- Quando tecla "R" é pressionada, chama `explodeParticles()`.

---

## 12. Loop de animação
```javascript
function animate() {
  ctx.fillStyle = 'rgba(17,17,17,0.2)';
  ctx.fillRect(0,0,canvas.width,canvas.height);

  particles.forEach(p => {
    p.update();
    p.draw();
  });

  requestAnimationFrame(animate);
}

animate();
```
- Desenha fundo semi-transparente para efeito de rastro.
- Atualiza e desenha todas as partículas.
- `requestAnimationFrame` cria loop de animação suave.

---

Fim do documento.


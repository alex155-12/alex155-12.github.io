---
layout: home
title: Buenas Prácticas de Mantenimiento de Sistemas de Información
---

<div style="background: linear-gradient(90deg, #b91c1c, #15803d); color: #ffffff; text-align: center; padding: 12px 16px; border-radius: 8px; font-weight: 600; margin-bottom: 20px;">
  🎄 ¡Feliz Navidad! Felices fiestas de parte del equipo de Buenas Prácticas de Mantenimiento y para mi amigo el toro🎅
</div>

Bienvenido al portal técnico sobre **Buenas Prácticas de Mantenimiento**, desarrollado por **Cristian Alfredo Nina Zapana** (APSTI - Puno).

## ¿Por qué es clave un mantenimiento planificado?
En laboratorios académicos, oficinas y empresas locales, la falta de mantenimiento preventivo provoca sobrecalentamiento, pérdida de información y caídas de red. Este sitio documenta estándares prácticos para evitar fallas críticas.

### Pilares del Mantenimiento Aplicado
* **Mantenimiento Preventivo de Hardware:** Limpieza interna periódica, renovación térmica y verificación de voltajes y ventilación.
* **Mantenimiento de Software y Sistemas:** Actualizaciones controladas, limpieza de archivos temporales, particionado lógico de discos (`C:`, `D:`, `F:`) y respaldos periódicos.
* **Seguridad y Control de Cambios:** Uso de control de versiones (Git/GitHub) para documentar configuraciones, scripts y políticas de mantenimiento.


<!-- BIENVENIDA CON COHETES NAVIDEÑOS A TODO COLOR -->
<canvas id="fireworks-canvas" style="position:fixed; inset:0; width:100vw; height:100vh; pointer-events:none; z-index:99999;"></canvas>
<script>
(function() {
  const canvas = document.getElementById('fireworks-canvas');
  if (!canvas) return;
  const ctx = canvas.getContext('2d');

  let w = canvas.width = window.innerWidth;
  let h = canvas.height = window.innerHeight;
  window.addEventListener('resize', () => {
    w = canvas.width = window.innerWidth;
    h = canvas.height = window.innerHeight;
  });

  // Colores vivos y saturados (se ven bien en fondo blanco y oscuro)
  const palette = ['#dc2626', '#16a34a', '#eab308', '#0284c7', '#db2777', '#7c3aed', '#ea580c'];
  const rockets = [];
  const sparks = [];
  const flashes = [];

  function spawnRocket(xRatio, targetYRatio, color) {
    const x = (xRatio ?? (0.15 + Math.random() * 0.7)) * w;
    const targetY = (targetYRatio ?? (0.18 + Math.random() * 0.32)) * h;
    rockets.push({
      x,
      y: h + 10,
      targetY,
      vy: -(9.5 + Math.random() * 3.5),
      color: color || palette[Math.floor(Math.random() * palette.length)],
      trail: []
    });
  }

  function burst(x, y, mainColor) {
    flashes.push({ x, y, radius: 12, alpha: 0.75, color: mainColor });
    const count = 75;
    for (let i = 0; i < count; i++) {
      const angle = (Math.PI * 2 * i) / count + (Math.random() - 0.5) * 0.25;
      const speed = 2.2 + Math.random() * 6.2;
      const color = Math.random() < 0.72
        ? mainColor
        : palette[Math.floor(Math.random() * palette.length)];
      sparks.push({
        x,
        y,
        vx: Math.cos(angle) * speed,
        vy: Math.sin(angle) * speed - 1.2,
        size: 3.2 + Math.random() * 2.8,
        color,
        alpha: 1,
        decay: 0.012 + Math.random() * 0.012,
        trail: []
      });
    }
  }

  // Salva inicial al instante (3 cohetes de bienvenida)
  spawnRocket(0.25, 0.28, '#dc2626');
  spawnRocket(0.50, 0.22, '#eab308');
  spawnRocket(0.75, 0.30, '#16a34a');

  let extraShots = 0;
  const maxExtraShots = 12;
  const timer = setInterval(() => {
    spawnRocket();
    if (Math.random() > 0.55) spawnRocket();
    extraShots++;
    if (extraShots >= maxExtraShots) clearInterval(timer);
  }, 380);

  let frames = 0;
  function loop() {
    frames++;
    ctx.clearRect(0, 0, w, h);

    // Destello del "PUM"
    for (let i = flashes.length - 1; i >= 0; i--) {
      const f = flashes[i];
      ctx.save();
      ctx.globalAlpha = f.alpha;
      ctx.beginPath();
      ctx.arc(f.x, f.y, f.radius, 0, Math.PI * 2);
      ctx.fillStyle = f.color;
      ctx.fill();
      ctx.restore();
      f.radius += 7;
      f.alpha -= 0.09;
      if (f.alpha <= 0) flashes.splice(i, 1);
    }

    // Cohetes subiendo con estela
    for (let i = rockets.length - 1; i >= 0; i--) {
      const r = rockets[i];
      r.trail.push({ x: r.x, y: r.y });
      if (r.trail.length > 10) r.trail.shift();

      r.y += r.vy;
      r.vy *= 0.985;

      for (let t = 0; t < r.trail.length; t++) {
        const pt = r.trail[t];
        ctx.beginPath();
        ctx.arc(pt.x, pt.y, (t + 1) * 0.45, 0, Math.PI * 2);
        ctx.fillStyle = r.color;
        ctx.globalAlpha = (t + 1) / r.trail.length * 0.8;
        ctx.fill();
      }
      ctx.globalAlpha = 1;

      ctx.beginPath();
      ctx.arc(r.x, r.y, 4.5, 0, Math.PI * 2);
      ctx.fillStyle = r.color;
      ctx.strokeStyle = '#111827';
      ctx.lineWidth = 1.2;
      ctx.fill();
      ctx.stroke();

      if (r.y <= r.targetY || r.vy >= -1.5) {
        burst(r.x, r.y, r.color);
        rockets.splice(i, 1);
      }
    }

    // Chispas reventando
    for (let i = sparks.length - 1; i >= 0; i--) {
      const s = sparks[i];
      s.trail.push({ x: s.x, y: s.y });
      if (s.trail.length > 6) s.trail.shift();

      s.x += s.vx;
      s.y += s.vy;
      s.vx *= 0.975;
      s.vy = s.vy * 0.975 + 0.11; // gravedad
      s.alpha -= s.decay;

      if (s.alpha <= 0) {
        sparks.splice(i, 1);
        continue;
      }

      ctx.save();
      ctx.globalAlpha = Math.max(0, s.alpha);

      if (s.trail.length > 1) {
        ctx.beginPath();
        ctx.moveTo(s.trail[0].x, s.trail[0].y);
        for (let t = 1; t < s.trail.length; t++) {
          ctx.lineTo(s.trail[t].x, s.trail[t].y);
        }
        ctx.strokeStyle = s.color;
        ctx.lineWidth = s.size * 0.7;
        ctx.stroke();
      }

      ctx.beginPath();
      ctx.arc(s.x, s.y, s.size, 0, Math.PI * 2);
      ctx.fillStyle = s.color;
      ctx.strokeStyle = 'rgba(17, 24, 39, 0.35)';
      ctx.lineWidth = 1;
      ctx.fill();
      ctx.stroke();
      ctx.restore();
    }

    if (rockets.length || sparks.length || flashes.length || extraShots < maxExtraShots || frames < 15) {
      requestAnimationFrame(loop);
    } else {
      canvas.remove();
    }
  }

  requestAnimationFrame(loop);
})();
</script>

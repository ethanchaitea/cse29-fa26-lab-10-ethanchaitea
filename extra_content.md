This is a bunch of meaningless filler and I'm <strong onclick="spawnFire(event)" style="cursor: pointer;">cooked</strong> for CSE-123 next quarter D:
(click the bold)

![La Jolla](./images/IMG_5321.JPEG)

<style>
  .fire {
    position: fixed;
    pointer-events: none;
    font-size: 24px;
    animation: rise 1s ease-out forwards;
  }

  @keyframes rise {
    from {
      transform: translateY(0);
      opacity: 1;
    }
    to {
      transform: translateY(-100px) scale(1.5);
      opacity: 0;
    }
  }
</style>

<script>
  function spawnFire(event) {
    for (let i = 0; i < 10; i++) {
      const fire = document.createElement("span");
      fire.className = "fire";
      fire.textContent = "🔥";
      fire.style.left = `${event.clientX + Math.random() * 80 - 40}px`;
      fire.style.top = `${event.clientY}px`;
      fire.style.animationDelay = `${Math.random() * 0.3}s`;

      document.body.appendChild(fire);
      setTimeout(() => fire.remove(), 1500);
    }
  }
</script>

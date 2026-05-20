<script>
  // DATOS
  const perros = [
    {
      id: 1,
      nombre: 'Max',
      raza: 'Golden Retriever',
      tamaño: 'Grande',
      precio: 8.50,
      descripcion: 'Max es el compañero perfecto para un paseo largo. Le encanta correr, jugar y recibir cariño. Muy amigable con niños y adultos.',
      etiquetas: ['Energético', 'Juguetón', 'Amigable'],
      imagen: '/max.jpg',
      disponible: true,
      calificacion: 4.9,
      reseñas: 42
    },
    {
      id: 2,
      nombre: 'Luna',
      raza: 'Labrador Negro',
      tamaño: 'Grande',
      precio: 7.00,
      descripcion: 'Luna es tranquila y muy obediente. Ideal para caminatas relajadas por el parque. Se lleva bien con todo el mundo.',
      etiquetas: ['Tranquila', 'Obediente', 'Cariñosa'],
      imagen: '/luna.jpg',
      disponible: true,
      calificacion: 4.8,
      reseñas: 38
    },
    {
      id: 3,
      nombre: 'Coco',
      raza: 'Beagle',
      tamaño: 'Mediano',
      precio: 6.00,
      descripcion: 'Coco es curioso y explorador. Le encanta olfatear cada rincón del parque. Una aventura garantizada con él.',
      etiquetas: ['Curioso', 'Explorador', 'Alegre'],
      imagen: '/coco.jpg',
      disponible: true,
      calificacion: 4.7,
      reseñas: 29
    },
    {
      id: 4,
      nombre: 'Bella',
      raza: 'Poodle Toy',
      tamaño: 'Pequeño',
      precio: 5.50,
      descripcion: 'Bella es elegante e inteligente. Perfecta para paseos cortos. Muy bien entrenada y siempre limpia.',
      etiquetas: ['Inteligente', 'Elegante', 'Dócil'],
      imagen: '/bella.jpg',
      disponible: false,
      calificacion: 4.9,
      reseñas: 55
    },
    {
      id: 5,
      nombre: 'Rocky',
      raza: 'Bulldog Francés',
      tamaño: 'Mediano',
      precio: 7.50,
      descripcion: 'Rocky es sociable y muy gracioso. Sus expresiones alegrarán tu paseo. Ideal para sacar fotos.',
      etiquetas: ['Sociable', 'Divertido', 'Relajado'],
      imagen: '/rocky.jpg',
      disponible: true,
      calificacion: 4.6,
      reseñas: 33
    },
    {
      id: 6,
      nombre: 'Mia',
      raza: 'Shih Tzu',
      tamaño: 'Pequeño',
      precio: 5.00,
      descripcion: 'Mia es tierna y muy calmada. Perfecta para personas que quieren compañía suave y tranquila en sus caminatas.',
      etiquetas: ['Tierna', 'Calmada', 'Compañera'],
      imagen: '/mia.jpg',
      disponible: true,
      calificacion: 4.8,
      reseñas: 47
    }
  ];

  // ESTADO
  let pagina = 'inicio';        
  let perroSeleccionado = null;
  let carrito = [];
  let horas = 1;
  let menuAbierto = false;

  // NAVEGACIÓN
  function ir(destino, perro = null) {
    pagina = destino;
    perroSeleccionado = perro;
    if (destino === 'detalle') horas = 1;
    menuAbierto = false;
    window.scrollTo({ top: 0, behavior: 'smooth' });
  }

  // CARRITO
  function agregarAlCarrito(perro, cantHoras) {
    const yaExiste = carrito.find(elemento => elemento.id === perro.id);
    if (yaExiste) {
      carrito = carrito.map(elemento =>
        elemento.id === perro.id
          ? { ...elemento, horas: elemento.horas + cantHoras }
          : elemento
      );
    } else {
      carrito = [...carrito, { ...perro, horas: cantHoras }];
    }
    ir('carrito');
  }

  function quitarDelCarrito(id) {
    carrito = carrito.filter(elemento => elemento.id !== id);
  }

  function confirmarReserva() {
    carrito = [];
    ir('confirmado');
  }

  // VALORES REACTIVOS
  $: totalCarrito = carrito.reduce((suma, elemento) => suma + elemento.precio * elemento.horas, 0);
  $: cantidadEnCarrito = carrito.length;
</script>

<!-- BARRA DE NAVEGACIÓN-->
<nav>
  <button class="logotipo" on:click={() => ir('inicio')}>🐾 PetRent</button>

  <button class="boton-menu" on:click={() => menuAbierto = !menuAbierto}>
    {menuAbierto ? '✕' : '☰'}
  </button>

  <ul class:abierto={menuAbierto}>
    <li><button class:activo={pagina === 'inicio'}   on:click={() => ir('inicio')}>Inicio</button></li>
    <li><button class:activo={pagina === 'catalogo'} on:click={() => ir('catalogo')}>Perros</button></li>
    <li>
      <button class:activo={pagina === 'carrito'} on:click={() => ir('carrito')}>
        🛒 Carrito
        {#if cantidadEnCarrito > 0}
          <span class="contador">{cantidadEnCarrito}</span>
        {/if}
      </button>
    </li>
  </ul>
</nav>

<!--PÁGINA: INICIO-->
{#if pagina === 'inicio'}
<main>

  <!-- Portada principal -->
  <section class="portada">
    <div class="portada-texto">
      <h1>Alquila un perro 🐶<br/><span>y haz tu día más feliz</span></h1>
      <p>¿Quieres salir a pasear pero no tienes perro? En PetRent te conectamos con perritos adorables listos para acompañarte.</p>
      <button class="boton-naranja" on:click={() => ir('catalogo')}>Ver perros disponibles</button>
    </div>
    <div class="portada-imagen">
       <img src="/inicio.jpg" alt="Huski" />
    </div>
  </section>

  <!-- Estadísticas -->
  <section class="estadisticas">
    <div class="estadistica"><strong>6+</strong><span>Perros disponibles</span></div>
    <div class="estadistica"><strong>200+</strong><span>Paseos realizados</span></div>
    <div class="estadistica"><strong>⭐ 4.8</strong><span>Valoración media</span></div>
    <div class="estadistica"><strong>100%</strong><span>Satisfacción</span></div>
  </section>

  <!-- Cómo funciona -->
  <section class="como-funciona">
    <h2>¿Cómo funciona?</h2>
    <p class="subtitulo">Solo 3 pasos para salir con tu nuevo amigo</p>
    <div class="pasos">
      <div class="paso">
        <div class="icono">🔍</div>
        <h3>1. Elige</h3>
        <p>Explora nuestros perros y encuentra el ideal para ti.</p>
      </div>
      <div class="paso">
        <div class="icono">📅</div>
        <h3>2. Reserva</h3>
        <p>Selecciona cuántas horas quieres disfrutar del paseo.</p>
      </div>
      <div class="paso">
        <div class="icono">🚶</div>
        <h3>3. ¡A pasear!</h3>
        <p>Recibe al perro en el punto acordado y disfruta.</p>
      </div>
    </div>
  </section>

  <!-- Perros destacados -->
  <section class="destacados">
    <div class="encabezado-seccion">
      <h2>Perros destacados</h2>
      <button class="enlace" on:click={() => ir('catalogo')}>Ver todos →</button>
    </div>
    <div class="cuadricula">
      {#each perros.filter(p => p.disponible).slice(0, 3) as perro}
        <div
          class="tarjeta"
          on:click={() => ir('detalle', perro)}
          role="button"
          tabindex="0"
          on:keydown={e => e.key === 'Enter' && ir('detalle', perro)}
        >
          <div class="tarjeta-imagen">
            <img src={perro.imagen} alt={perro.nombre} loading="lazy" />
            <span class="etiqueta-tamaño">{perro.tamaño}</span>
          </div>
          <div class="tarjeta-cuerpo">
            <div class="tarjeta-encabezado">
              <div>
                <h3>{perro.nombre}</h3>
                <small>{perro.raza}</small>
              </div>
              <div class="precio">${perro.precio.toFixed(2)}<span>/h</span></div>
            </div>
            <div class="calificacion">⭐ {perro.calificacion} <span>({perro.reseñas})</span></div>
            <div class="etiquetas">
              {#each perro.etiquetas as etiqueta}
                <span class="etiqueta">{etiqueta}</span>
              {/each}
            </div>
            <button class="boton-naranja ancho-completo" on:click|stopPropagation={() => ir('detalle', perro)}>
              Ver detalle
            </button>
          </div>
        </div>
      {/each}
    </div>
  </section>

  <!-- Llamada a la acción -->
  <section class="llamada-accion">
    <h2>¿Listo para dar el primer paso? 🐾</h2>
    <p>Encuentra a tu compañero de paseo ideal hoy mismo.</p>
    <button class="boton-naranja" on:click={() => ir('catalogo')}>Explorar perros</button>
  </section>

</main>

<!--CATÁLOGO-->
{:else if pagina === 'catalogo'}
<main>
  <section class="encabezado-pagina">
    <h1>🐾 Nuestros perritos</h1>
    <p>Elige al compañero perfecto para tu próximo paseo</p>
  </section>
  <div class="contenedor">
    <div class="cuadricula">
      {#each perros as perro}
        <div class="tarjeta" class:no-disponible={!perro.disponible}>
          <div class="tarjeta-imagen">
            <img src={perro.imagen} alt={perro.nombre} loading="lazy" />
            {#if !perro.disponible}
              <div class="capa-no-disponible">No disponible</div>
            {/if}
            <span class="etiqueta-tamaño">{perro.tamaño}</span>
          </div>
          <div class="tarjeta-cuerpo">
            <div class="tarjeta-encabezado">
              <div>
                <h3>{perro.nombre}</h3>
                <small>{perro.raza}</small>
              </div>
              <div class="precio">${perro.precio.toFixed(2)}<span>/h</span></div>
            </div>
            <div class="calificacion">⭐ {perro.calificacion} <span>({perro.reseñas} reseñas)</span></div>
            <div class="etiquetas">
              {#each perro.etiquetas as etiqueta}
                <span class="etiqueta">{etiqueta}</span>
              {/each}
            </div>
            <button
              class="boton-naranja ancho-completo"
              disabled={!perro.disponible}
              on:click={() => ir('detalle', perro)}
            >
              {perro.disponible ? 'Ver detalle' : 'No disponible'}
            </button>
          </div>
        </div>
      {/each}
    </div>
  </div>
</main>

<!--PÁGINA: DETALLE DEL PERRO-->
{:else if pagina === 'detalle' && perroSeleccionado}
<main>
  <div class="contenedor">
    <button class="volver" on:click={() => ir('catalogo')}>← Volver al catálogo</button>
    <div class="vista-detalle">

      <div class="columna-imagen">
        <img src={perroSeleccionado.imagen} alt={perroSeleccionado.nombre} />
        <div class="etiquetas" style="margin-top:1rem">
          {#each perroSeleccionado.etiquetas as etiqueta}
            <span class="etiqueta">{etiqueta}</span>
          {/each}
        </div>
      </div>

      <div class="columna-info">
        <div class="tarjeta-encabezado">
          <div>
            <h1>{perroSeleccionado.nombre}</h1>
            <p class="raza-detalle">{perroSeleccionado.raza} · {perroSeleccionado.tamaño}</p>
          </div>
          <div class="precio grande">
            ${perroSeleccionado.precio.toFixed(2)}<span>/hora</span>
          </div>
        </div>

        <div class="calificacion" style="margin:0.5rem 0 1.2rem">
          ⭐ {perroSeleccionado.calificacion} ({perroSeleccionado.reseñas} reseñas)
        </div>

        <div class="estado" class:disponible={perroSeleccionado.disponible}>
          {perroSeleccionado.disponible ? '✓ Disponible ahora' : '✗ No disponible'}
        </div>

        <p class="descripcion">{perroSeleccionado.descripcion}</p>

        {#if perroSeleccionado.disponible}
          <label class="etiqueta-horas">Duración del paseo</label>
          <div class="control-horas">
            <button on:click={() => horas = Math.max(1, horas - 1)}>−</button>
            <span>{horas} {horas === 1 ? 'hora' : 'horas'}</span>
            <button on:click={() => horas = Math.min(8, horas + 1)}>+</button>
          </div>

          <div class="caja-total">
            <span>Total estimado</span>
            <strong>${(perroSeleccionado.precio * horas).toFixed(2)}</strong>
          </div>

          <button
            class="boton-naranja ancho-completo"
            on:click={() => agregarAlCarrito(perroSeleccionado, horas)}
          >
            🛒 Agregar al carrito
          </button>
        {:else}
          <div class="aviso-no-disponible">
            Este perrito no está disponible ahora. ¡Vuelve pronto!
          </div>
        {/if}
      </div>

    </div>
  </div>
</main>

<!--CARRITO-->
{:else if pagina === 'carrito'}
<main>
  <div class="contenedor angosto">
    <h1 style="margin-bottom:1.5rem">🛒 Tu carrito</h1>

    {#if carrito.length === 0}
      <div class="carrito-vacio">
        <p style="font-size:3rem">🐾</p>
        <p>Tu carrito está vacío</p>
        <button class="boton-naranja" on:click={() => ir('catalogo')}>Ver perros</button>
      </div>
    {:else}
      {#each carrito as elemento}
        <div class="elemento-carrito">
          <img src={elemento.imagen} alt={elemento.nombre} />
          <div class="info-elemento">
            <strong>{elemento.nombre}</strong>
            <small>{elemento.raza}</small>
            <span>{elemento.horas} {elemento.horas === 1 ? 'hora' : 'horas'} × ${elemento.precio.toFixed(2)}</span>
          </div>
          <div class="precio-elemento">${(elemento.precio * elemento.horas).toFixed(2)}</div>
          <button class="boton-quitar" on:click={() => quitarDelCarrito(elemento.id)}>✕</button>
        </div>
      {/each}

      <div class="total-final">
        <span>Total</span>
        <strong>${totalCarrito.toFixed(2)}</strong>
      </div>

      <button class="boton-naranja ancho-completo" on:click={confirmarReserva}>
        Confirmar reserva
      </button>
      <button class="enlace centrado" on:click={() => ir('catalogo')}>
        Agregar más perros
      </button>
    {/if}
  </div>
</main>

<!--RESERVA CONFIRMADA-->
{:else if pagina === 'confirmado'}
<main>
  <div class="contenedor angosto centrado">
    <div class="icono-confirmacion">✓</div>
    <h1>¡Reserva confirmada!</h1>
    <p>Tu paseo ha sido reservado con éxito. Recibirás un correo con los detalles del punto de encuentro.</p>
    <button class="boton-naranja" on:click={() => ir('inicio')}>Volver al inicio</button>
  </div>
</main>
{/if}

<!-- PIE DE PÁGINA -->
<footer>
  <p>🐾 <strong>PetRent</strong> — Alquiler de perros para paseos · Hecho con Svelte</p>
</footer>


<style>
  :global(*, *::before, *::after) { box-sizing: border-box; margin: 0; padding: 0; }
  :global(body) {
    font-family: 'Segoe UI', system-ui, sans-serif;
    background: #ffffff;
    color: #2d2d2d;
    line-height: 1.6;
  }
  :global(img) { display: block; max-width: 100%; }
  :global(button) { font-family: inherit; cursor: pointer; }

  /* NAVEGACIÓN */
  nav {
    position: sticky; top: 0; z-index: 100;
    background: #fff;
    border-bottom: 1px solid #f0ede8;
    padding: 0 1.5rem;
    height: 64px;
    display: flex; align-items: center; justify-content: space-between;
  }
  .logotipo {
    background: none; border: none;
    font-size: 1.3rem; font-weight: 800; color: #e07b39;
  }
  nav ul { display: flex; gap: 0.5rem; list-style: none; }
  nav ul button {
    background: none; border: none;
    padding: 8px 14px; border-radius: 8px;
    font-size: 0.9rem; font-weight: 500; color: #555;
    transition: background 0.15s, color 0.15s;
    display: flex; align-items: center; gap: 6px;
  }
  nav ul button:hover,
  nav ul button.activo { background: #fff3ea; color: #e07b39; }
  .contador {
    background: #e07b39; color: #fff;
    font-size: 0.7rem; font-weight: 700;
    width: 18px; height: 18px; border-radius: 50%;
    display: inline-flex; align-items: center; justify-content: center;
  }
  .boton-menu { display: none; background: none; border: none; font-size: 1.4rem; color: #333; }

  /*ESTRUCTURA*/
  main { min-height: calc(100vh - 64px - 70px); }
  .contenedor { max-width: 1100px; margin: 0 auto; padding: 2rem 1.5rem; }
  .angosto { max-width: 680px; }
  .centrado { text-align: center; padding-top: 5rem; }

  /*BOTONES*/
  .boton-naranja {
    background: #e07b39; color: #fff;
    border: none; padding: 13px 28px;
    border-radius: 12px; font-size: 0.95rem; font-weight: 700;
    transition: background 0.2s, transform 0.1s;
  }
  .boton-naranja:hover:not(:disabled) { background: #c9622a; transform: translateY(-1px); }
  .boton-naranja:disabled { background: #ccc; cursor: not-allowed; transform: none; }
  .boton-naranja.ancho-completo { width: 100%; margin-top: 0.75rem; }
  .enlace { background: none; border: none; color: #e07b39; font-weight: 600; text-decoration: underline; }
  .enlace.centrado { display: block; margin: 0.75rem auto 0; text-align: center; }
  .volver { background: none; border: none; color: #e07b39; font-weight: 600; margin-bottom: 1.5rem; display: inline-block; }

  /*TARJETAS*/
  .cuadricula {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(290px, 1fr));
    gap: 1.5rem;
  }
  .tarjeta {
    background: #fff; border-radius: 16px;
    border: 1px solid #f0ede8;
    box-shadow: 0 2px 10px rgba(0,0,0,0.05);
    overflow: hidden; transition: transform 0.2s, box-shadow 0.2s;
    cursor: pointer;
  }
  .tarjeta:hover { transform: translateY(-4px); box-shadow: 0 8px 24px rgba(0,0,0,0.09); }
  .tarjeta.no-disponible { opacity: 0.7; }
  .tarjeta-imagen { position: relative; height: 200px; overflow: hidden; }
  .tarjeta-imagen img { width: 100%; height: 100%; object-fit: cover; transition: transform 0.3s; }
  .tarjeta:hover .tarjeta-imagen img { transform: scale(1.04); }
  .capa-no-disponible {
    position: absolute; inset: 0;
    background: rgba(0,0,0,0.45);
    color: #fff; font-weight: 700;
    display: flex; align-items: center; justify-content: center;
  }
  .etiqueta-tamaño {
    position: absolute; top: 10px; left: 10px;
    background: #fff; color: #e07b39;
    font-size: 0.72rem; font-weight: 700;
    padding: 3px 10px; border-radius: 20px;
  }
  .tarjeta-cuerpo { padding: 1rem 1.1rem 1.2rem; display: flex; flex-direction: column; gap: 0.5rem; }
  .tarjeta-encabezado { display: flex; justify-content: space-between; align-items: flex-start; }
  .tarjeta-encabezado h3 { font-size: 1.05rem; font-weight: 700; }
  .tarjeta-encabezado small { color: #999; font-size: 0.8rem; }
  .precio { font-size: 1.15rem; font-weight: 800; color: #e07b39; text-align: right; }
  .precio span, .grande span { font-size: 0.72rem; color: #bbb; display: block; }
  .grande { font-size: 1.8rem; }
  .calificacion { font-size: 0.82rem; color: #666; }
  .calificacion span { color: #bbb; }
  .etiquetas { display: flex; flex-wrap: wrap; gap: 5px; }
  .etiqueta {
    background: #fff3ea; color: #c5622a;
    font-size: 0.72rem; font-weight: 600;
    padding: 3px 10px; border-radius: 20px;
  }

  /*PORTADA*/
  .portada {
    display: flex; align-items: center; gap: 3rem;
    max-width: 1100px; margin: 0 auto; padding: 4rem 1.5rem;
  }
  .portada-texto { flex: 1; }
  .portada-texto h1 { font-size: 2.6rem; font-weight: 800; line-height: 1.2; margin-bottom: 1rem; }
  .portada-texto h1 span { color: #e07b39; }
  .portada-texto p { color: #666; font-size: 1rem; max-width: 440px; margin-bottom: 2rem; }
  .portada-imagen { flex: 1; max-width: 480px; }
  .portada-imagen img { width: 100%; height: 360px; object-fit: cover; border-radius: 20px; }

  /* ESTADÍSTICAS*/
  .estadisticas {
    background: #e07b39; padding: 2.5rem 1.5rem;
    display: grid; grid-template-columns: repeat(auto-fit, minmax(140px, 1fr));
    gap: 1rem; text-align: center;
  }
  .estadistica strong { display: block; font-size: 1.9rem; color: #fff; font-weight: 800; }
  .estadistica span { font-size: 0.82rem; color: rgba(255,255,255,0.8); }

  /*CÓMO FUNCIONA*/
  .como-funciona { background: #fafaf8; padding: 4rem 1.5rem; text-align: center; }
  .como-funciona h2, h2 { font-size: 1.9rem; font-weight: 800; margin-bottom: 0.4rem; }
  .subtitulo { color: #999; font-size: 0.95rem; margin-bottom: 2.5rem; }
  .pasos {
    display: grid; grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
    gap: 1.5rem; max-width: 900px; margin: 0 auto;
  }
  .paso { background: #fff; border-radius: 16px; border: 1px solid #f0ede8; padding: 2rem 1.5rem; }
  .icono { font-size: 2.2rem; margin-bottom: 0.5rem; }
  .paso h3 { font-size: 1rem; font-weight: 700; margin-bottom: 0.4rem; }
  .paso p { color: #777; font-size: 0.88rem; }

  /* DESTACADOS */
  .destacados { padding: 4rem 0; }
  .encabezado-seccion {
    display: flex; justify-content: space-between; align-items: center;
    max-width: 1100px; margin: 0 auto 1.5rem; padding: 0 1.5rem;
  }
  .encabezado-seccion h2 { margin: 0; }
  .encabezado-pagina { text-align: center; padding: 3rem 1.5rem 1.5rem; }
  .encabezado-pagina h1 { font-size: 2rem; font-weight: 800; margin-bottom: 0.4rem; }
  .encabezado-pagina p { color: #999; }

  /*DETALLE*/
  .vista-detalle { display: grid; grid-template-columns: 1fr 1fr; gap: 3rem; align-items: start; }
  .columna-imagen img { width: 100%; height: 380px; object-fit: cover; border-radius: 20px; }
  .columna-info { display: flex; flex-direction: column; gap: 0; }
  .columna-info h1 { font-size: 2rem; font-weight: 800; }
  .raza-detalle { color: #999; font-size: 0.9rem; margin: 4px 0 0; }
  .estado { padding: 6px 14px; border-radius: 20px; font-size: 0.82rem; font-weight: 700; width: fit-content; margin: 0.8rem 0; }
  .estado.disponible { background: #e8f5e9; color: #2e7d32; }
  .estado:not(.disponible) { background: #ffebee; color: #c62828; }
  .descripcion { color: #666; font-size: 0.93rem; line-height: 1.7; margin-bottom: 1.2rem; }
  .etiqueta-horas { font-size: 0.85rem; font-weight: 600; color: #555; margin-bottom: 0.5rem; display: block; }
  .control-horas {
    display: flex; align-items: center;
    border: 1.5px solid #e8e5e0; border-radius: 12px;
    overflow: hidden; width: fit-content;
  }
  .control-horas button {
    width: 42px; height: 42px; background: #f5f4f2; border: none;
    font-size: 1.2rem; font-weight: 700; color: #555; transition: background 0.15s;
  }
  .control-horas button:hover { background: #ebe9e5; }
  .control-horas span { padding: 0 1.5rem; font-weight: 700; font-size: 0.95rem; min-width: 90px; text-align: center; }
  .caja-total {
    display: flex; justify-content: space-between; align-items: center;
    background: #fff3ea; border-radius: 12px; padding: 0.85rem 1.1rem;
    margin: 1rem 0 0; font-size: 0.9rem; color: #666;
  }
  .caja-total strong { font-size: 1.4rem; color: #e07b39; }
  .aviso-no-disponible { background: #fff3ea; color: #c9622a; border-radius: 12px; padding: 1rem; font-size: 0.88rem; margin-top: 1rem; }

  /* CARRITO */
  .carrito-vacio { text-align: center; padding: 4rem 0; color: #999; display: flex; flex-direction: column; align-items: center; gap: 1rem; }
  .elemento-carrito {
    display: flex; align-items: center; gap: 1rem;
    border: 1px solid #f0ede8; border-radius: 14px;
    padding: 0.9rem; margin-bottom: 0.75rem; background: #fff;
  }
  .elemento-carrito img { width: 70px; height: 70px; object-fit: cover; border-radius: 10px; flex-shrink: 0; }
  .info-elemento { flex: 1; display: flex; flex-direction: column; gap: 2px; }
  .info-elemento strong { font-size: 0.95rem; }
  .info-elemento small { color: #999; font-size: 0.78rem; }
  .info-elemento span { color: #777; font-size: 0.82rem; }
  .precio-elemento { font-weight: 700; color: #e07b39; font-size: 1rem; }
  .boton-quitar { background: none; border: none; color: #ccc; font-size: 1rem; padding: 4px 8px; }
  .boton-quitar:hover { color: #e53935; }
  .total-final {
    display: flex; justify-content: space-between;
    font-size: 1.1rem; font-weight: 700;
    border-top: 2px solid #f0ede8; padding-top: 1rem; margin-top: 0.5rem;
  }
  .total-final strong { color: #e07b39; font-size: 1.4rem; }

  /* CONFIRMACIÓN*/
  .icono-confirmacion {
    width: 80px; height: 80px; background: #4caf50; color: #fff;
    font-size: 2.5rem; border-radius: 50%;
    display: flex; align-items: center; justify-content: center;
    margin: 0 auto 1.5rem;
  }
  .centrado p { color: #777; margin: 0.75rem auto 2rem; max-width: 380px; }

  /*LLAMADA A LA ACCIÓN*/
  .llamada-accion { background: #fff3ea; text-align: center; padding: 4rem 1.5rem; }
  .llamada-accion h2 { margin-bottom: 0.5rem; }
  .llamada-accion p { color: #888; margin-bottom: 1.5rem; }

  /*PIE DE PÁGINA*/
  footer { background: #2d2d2d; color: #aaa; text-align: center; padding: 1.5rem; font-size: 0.85rem; }
  footer strong { color: #e07b39; }

  /*RESPONSIVE*/
  @media (max-width: 768px) {
    .portada { flex-direction: column; padding: 2rem 1.5rem; text-align: center; }
    .portada-texto h1 { font-size: 1.9rem; }
    .portada-texto p { margin: 0 auto 1.5rem; }
    .portada-imagen { width: 100%; max-width: 100%; }
    .portada-imagen img { height: 240px; }
    .vista-detalle { grid-template-columns: 1fr; gap: 1.5rem; }
    .columna-imagen img { height: 240px; }
    .encabezado-seccion { flex-direction: column; align-items: flex-start; gap: 0.4rem; }
    .boton-menu { display: block; }
    nav ul {
      display: none; position: absolute;
      top: 64px; left: 0; right: 0;
      background: #fff; flex-direction: column;
      padding: 1rem 1.5rem 1.5rem;
      box-shadow: 0 4px 12px rgba(0,0,0,0.08);
      border-top: 1px solid #f0ede8;
    }
    nav ul.abierto { display: flex; }
  }
</style>

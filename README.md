<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Sillar & Misti | StoryMap Interactivo · Arequipa 2D/1N</title>
    <style>
        :root {
            --azul: #0B3C6E;
            --rojo: #C4512E;
            --oro: #F2A01F;
            --verde: #2FA66A;
            --crema: #FFF6E8;
            --blanco: #FFFFFF;
            --texto: #1F2937;
        }
        * { margin: 0; padding: 0; box-sizing: border-box; font-family: 'Segoe UI', system-ui, -apple-system, sans-serif; }
        html { scroll-behavior: smooth; }
        body { background: var(--crema); color: var(--texto); overflow-x: hidden; }

        /* BARRA SUPERIOR */
        header {
            background: rgba(255, 255, 255, 0.96); backdrop-filter: blur(8px);
            padding: 0.9rem 6%; display: flex; justify-content: space-between; align-items: center;
            position: sticky; top: 0; z-index: 900; box-shadow: 0 2px 15px rgba(11,60,110,0.1);
        }
        .brand { display: flex; align-items: center; gap: 0.6rem; font-size: 1.4rem; font-weight: 900; color: var(--azul); }
        .brand span { color: var(--rojo); }
        nav { display: flex; gap: 1.5rem; align-items: center; }
        nav a { text-decoration: none; color: var(--azul); font-weight: 700; font-size: 0.92rem; transition: 0.2s; }
        nav a:hover { color: var(--rojo); }
        .btn-nav { background: var(--rojo); color: var(--blanco) !important; padding: 0.55rem 1.2rem; border-radius: 25px; }

        /* 1. PORTADA (HERO) */
        .portada {
            min-height: 88vh; display: flex; flex-direction: column; justify-content: center; align-items: center; text-align: center;
            background: linear-gradient(135deg, rgba(11,60,110,0.85), rgba(196,81,46,0.78)),
                        url('https://pexels.com') center/cover no-repeat;
            color: var(--blanco); padding: 4rem 1.5rem; position: relative;
        }
        .etiqueta { background: var(--oro); color: var(--azul); font-weight: 900; padding: 0.4rem 1.2rem; border-radius: 30px; font-size: 0.85rem; letter-spacing: 1px; text-transform: uppercase; margin-bottom: 1rem; }
        .portada h1 { font-size: 4rem; font-weight: 900; letter-spacing: 2px; text-shadow: 0 4px 15px rgba(0,0,0,0.3); }
        .portada .lema { font-size: 1.4rem; font-style: italic; margin: 0.8rem 0 2rem; opacity: 0.95; }
        .arcos-decor { position: absolute; bottom: 0; left: 0; width: 100%; height: 22px; background: radial-gradient(circle at 20px 22px, var(--crema) 18px, transparent 19px); background-size: 40px 22px; }

        .btn-principal {
            background: var(--oro); color: var(--azul); padding: 1rem 2.4rem; border-radius: 35px;
            font-weight: 900; font-size: 1.1rem; text-decoration: none; border: none; cursor: pointer;
            box-shadow: 0 8px 20px rgba(242,160,31,0.4); transition: 0.25s; display: inline-flex; align-items: center; gap: 0.5rem;
        }
        .btn-principal:hover { transform: translateY(-3px) scale(1.02); }

        /* SECCIONES */
        section { padding: 4.5rem 6%; max-width: 1220px; margin: auto; }
        .sec-head { text-align: center; margin-bottom: 2.8rem; }
        .sec-head h2 { font-size: 2.3rem; color: var(--azul); font-weight: 900; }
        .sec-head p { color: #4B5563; font-size: 1.05rem; margin-top: 0.3rem; }

        /* 2. PRESENTACIÓN + VIDEO */
        .presentacion-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 2.5rem; align-items: center; background: var(--blanco); padding: 2.5rem; border-radius: 24px; box-shadow: 0 10px 30px rgba(11,60,110,0.08); }
        .datos-rapidos { display: grid; grid-template-columns: 1fr 1fr; gap: 1rem; margin-top: 1.5rem; }
        .dato-pill { background: var(--crema); padding: 1rem; border-radius: 14px; border-left: 5px solid var(--rojo); }
        .dato-pill strong { display: block; color: var(--azul); font-size: 1.15rem; }
        .dato-pill span { font-size: 0.85rem; color: #555; }
        .video-frame { border-radius: 18px; overflow: hidden; box-shadow: 0 8px 25px rgba(0,0,0,0.15); aspect-ratio: 16/9; }
        .video-frame iframe { width: 100%; height: 100%; border: none; }

        /* 3. STORYMAP INTERACTIVO + GOOGLE EARTH */
        .storymap-box {
            display: grid; grid-template-columns: 1.05fr 1.15fr; gap: 1.8rem;
            background: var(--blanco); padding: 1.8rem; border-radius: 24px; box-shadow: 0 12px 35px rgba(11,60,110,0.1);
        }
        .lista-paradas { display: flex; flex-direction: column; gap: 0.85rem; }
        .parada-btn {
            display: flex; align-items: center; gap: 1rem; padding: 1rem 1.2rem; border-radius: 16px;
            border: 2px solid #E5E7EB; background: var(--crema); cursor: pointer; text-align: left; transition: 0.25s;
        }
        .parada-btn:hover { border-color: var(--oro); transform: translateX(4px); }
        .parada-btn.activa { background: var(--azul); color: var(--blanco); border-color: var(--azul); box-shadow: 0 6px 18px rgba(11,60,110,0.25); }
        .parada-num { width: 38px; height: 38px; border-radius: 50%; background: var(--rojo); color: var(--blanco); font-weight: 900; display: flex; align-items: center; justify-content: center; flex-shrink: 0; }
        .parada-btn.activa .parada-num { background: var(--oro); color: var(--azul); }
        .parada-meta small { display: block; font-weight: 700; opacity: 0.8; font-size: 0.78rem; }
        .parada-meta strong { font-size: 1.05rem; }

        .visor-story { display: flex; flex-direction: column; gap: 1rem; }
        .foto-destino-wrap { position: relative; border-radius: 18px; overflow: hidden; height: 240px; }
        .foto-destino-wrap img { width: 100%; height: 100%; object-fit: cover; transition: 0.4s; }
        .foto-caption { position: absolute; bottom: 0; left: 0; right: 0; background: linear-gradient(transparent, rgba(0,0,0,0.85)); color: var(--blanco); padding: 1.2rem; }
        .foto-caption h3 { font-size: 1.3rem; color: var(--oro); }
        .foto-caption p { font-size: 0.9rem; }

        .mapa-satelite { border-radius: 18px; overflow: hidden; height: 250px; border: 3px solid var(--azul); position: relative; }
        .mapa-satelite iframe { width: 100%; height: 100%; border: none; }
        .badge-earth { position: absolute; top: 10px; right: 10px; background: rgba(11,60,110,0.9); color: var(--blanco); padding: 0.3rem 0.8rem; border-radius: 20px; font-size: 0.75rem; font-weight: 700; z-index: 10; }

        /* 4. PRECIOS, INCLUYE / NO INCLUYE */
        .tarifa-grid { display: grid; grid-template-columns: 1fr 1.2fr; gap: 2rem; align-items: stretch; }
        .precio-card {
            background: linear-gradient(145deg, var(--azul), #062342); color: var(--blanco);
            border-radius: 24px; padding: 2.8rem 2rem; text-align: center; display: flex; flex-direction: column; justify-content: center;
        }
        .precio-grande { font-size: 4rem; font-weight: 900; color: var(--oro); line-height: 1; margin: 0.8rem 0; }
        .incluye-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 1.2rem; }
        .box-inc { background: var(--blanco); padding: 1.8rem; border-radius: 20px; box-shadow: 0 6px 20px rgba(0,0,0,0.05); }
        .box-inc.si { border-top: 6px solid var(--verde); }
        .box-inc.no { border-top: 6px solid var(--rojo); }
        .box-inc h3 { margin-bottom: 1rem; font-size: 1.2rem; }
        .box-inc ul { list-style: none; font-size: 0.92rem; }
        .box-inc li { margin-bottom: 0.65rem; display: flex; gap: 0.5rem; }

        /* PASAPORTE DIDÁCTICO */
        .pasaporte-strip { background: var(--blanco); border: 3px dashed var(--oro); border-radius: 22px; padding: 2rem; text-align: center; margin-top: 2.5rem; }
        .sellos-row { display: flex; justify-content: center; flex-wrap: wrap; gap: 0.8rem; margin: 1.2rem 0; }
        .sello-chip { padding: 0.7rem 1.2rem; border-radius: 12px; border: 2px solid #D1D5DB; background: var(--crema); font-weight: 800; cursor: pointer; color: #4B5563; transition: 0.2s; }
        .sello-chip.sellado { background: #FDECE8; border-color: var(--rojo); color: var(--rojo); transform: rotate(-2deg) scale(1.05); }

        /* 5. CONTRAPORTADA */
        .contraportada {
            background: linear-gradient(135deg, var(--rojo), var(--azul)); color: var(--blanco);
            text-align: center; padding: 5rem 1.5rem 4rem; margin-top: 3rem; position: relative;
        }
        .contraportada h2 { font-size: 2.6rem; font-weight: 900; letter-spacing: 1px; }
        .contraportada .sub { color: var(--oro); font-size: 1.3rem; font-weight: 700; margin: 0.5rem 0 2rem; }
        .contacto-card {
            background: var(--crema); color: var(--azul); max-width: 600px; margin: 0 auto 2rem;
            padding: 2rem; border-radius: 22px; box-shadow: 0 10px 30px rgba(0,0,0,0.2);
        }
        .contacto-card p { margin: 0.4rem 0; font-weight: 700; font-size: 1rem; }

        /* PÁGINA / MODAL DE RESERVA INTERACTIVA */
        .modal-reserva {
            display: none; position: fixed; inset: 0; background: rgba(11,60,110,0.88); z-index: 2000;
            justify-content: center; align-items: center; padding: 1rem; overflow-y: auto;
        }
        .modal-reserva.abierto { display: flex; }
        .modal-contenido {
            background: var(--crema); max-width: 520px; width: 100%; border-radius: 24px; padding: 2.2rem;
            position: relative; box-shadow: 0 20px 50px rgba(0,0,0,0.4); border-top: 8px solid var(--oro);
        }
        .cerrar-modal { position: absolute; top: 15px; right: 18px; background: var(--rojo); color: var(--blanco); border: none; width: 34px; height: 34px; border-radius: 50%; font-weight: 900; cursor: pointer; font-size: 1.1rem; }
        .form-grupo { margin-bottom: 1rem; text-align: left; }

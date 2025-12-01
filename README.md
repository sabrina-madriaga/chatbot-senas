https://chatbot-senas-jn6k-vrj33s8po-sabrina-madriagas-projects.vercel.app
/*
Chatbot de señas (React single-file)
Instrucciones rápidas:
1) Coloca tus imágenes en /public/senas/ con el nombre EXACTO indicado en el campo `image` dentro del objeto de cada seña (por ejemplo: public/senas/hola.jpg).
   - Se aceptan .jpg .jpeg .png
   - Los nombres en el dataset ya vienen en minúsculas y sin espacios (espacios -> guion_bajo si decides cambiar).
2) Edita las descripciones y las URLs de video (YouTube) en la constante `SENAS_DATA` abajo.
3) Para desplegar en Vercel: sube todo a un repositorio (por ejemplo con Create React App o Vite), asegúrate de que la carpeta public/senas esté commiteada, y conecta el repo en Vercel.


- Archivo: ChatbotSenas.jsx (componente React, export default)
- Requisitos: TailwindCSS opcional (estilos ya incluidos con clases tailwind). Si no usas Tailwind, las clases se verán básicas.

Descripción del comportamiento:
- El usuario escribe una palabra clave (autocompletado sugerido).
- Al seleccionar/confirmar, se muestra: imagen (dibujo de la seña), descripción y botón "Ver video" que abre la URL en nueva pestaña.
- No hay función de "responder preguntas".

*/

import React, { useState, useMemo } from "react";

// Datos iniciales: 30 palabras relacionadas con glosario scout (puedes editarlas)
const SENAS_DATA = {
  hola: { image: "hola.jpg", description: "Seña para saludar: palma abierta frente al pecho y movimiento hacia fuera.", video: "https://www.youtube.com/watch?v=dQw4w9WgXcQ" },
  gracias: { image: "gracias.jpg", description: "Seña para agradecer: mano desde la barbilla hacia adelante.", video: "https://www.youtube.com/watch?v=dQw4w9WgXcQ" },
  familia: { image: "familia.jpg", description: "Seña para familia: manos formando un círculo en frente del cuerpo.", video: "https://www.youtube.com/watch?v=dQw4w9WgXcQ" },
  amor: { image: "amor.jpg", description: "Seña para amor: mano en el pecho con dos toques.", video: "https://www.youtube.com/watch?v=dQw4w9WgXcQ" },
  perdon: { image: "perdon.jpg", description: "Seña para perdón: dedo índice sobre el labio y giro ligero.", video: "https://www.youtube.com/watch?v=dQw4w9WgXcQ" },
  comer: { image: "comer.jpg", description: "Seña para comer: dedos a la boca como simulando comer.", video: "https://www.youtube.com/watch?v=dQw4w9WgXcQ" },
  beber: { image: "beber.jpg", description: "Seña para beber: mano en forma de vaso a la boca.", video: "https://www.youtube.com/watch?v=dQw4w9WgXcQ" },
  amigo: { image: "amigo.jpg", description: "Seña para amigo: manos entrelazadas a la altura del pecho.", video: "https://www.youtube.com/watch?v=dQw4w9WgXcQ" },
  mama: { image: "mama.jpg", description: "Seña para mamá: mano abierta en la mejilla (lado materno según normativa local).", video: "https://www.youtube.com/watch?v=dQw4w9WgXcQ" },
  papa: { image: "papa.jpg", description: "Seña para papá: mano abierta en la frente (lado paterno según normativa local).", video: "https://www.youtube.com/watch?v=dQw4w9WgXcQ" },
  casa: { image: "casa.jpg", description: "Seña para casa: manos formando el techo de una casita.", video: "https://www.youtube.com/watch?v=dQw4w9WgXcQ" },
  escuela: { image: "escuela.jpg", description: "Seña para escuela: mano simulando abrir un cuaderno.", video: "https://www.youtube.com/watch?v=dQw4w9WgXcQ" },
  bonito: { image: "bonito.jpg", description: "Seña para bonito: mano que pasa por la mejilla con gesto de admiración.", video: "https://www.youtube.com/watch?v=dQw4w9WgXcQ" },
  malo: { image: "malo.jpg", description: "Seña para malo: gesto de desaprobación con la mano.", video: "https://www.youtube.com/watch?v=dQw4w9WgXcQ" },
  feliz: { image: "feliz.jpg", description: "Seña para feliz: manos abiertas moviéndose hacia los lados del pecho.", video: "https://www.youtube.com/watch?v=dQw4w9WgXcQ" },
  triste: { image: "triste.jpg", description: "Seña para triste: manos descendiendo por el rostro como lágrimas.", video: "https://www.youtube.com/watch?v=dQw4w9WgXcQ" },
  ayudar: { image: "ayudar.jpg", description: "Seña para ayudar: una mano apoya a la otra y se impulsa hacia adelante.", video: "https://www.youtube.com/watch?v=dQw4w9WgXcQ" },
  jugar: { image: "jugar.jpg", description: "Seña para jugar: manos formando garras que se mueven con ritmo.", video: "https://www.youtube.com/watch?v=dQw4w9WgXcQ" },
  dormir: { image: "dormir.jpg", description: "Seña para dormir: mano en la mejilla simulando descansar.", video: "https://www.youtube.com/watch?v=dQw4w9WgXcQ" },
  trabajar: { image: "trabajar.jpg", description: "Seña para trabajar: manos simulando herramientas que se mueven.", video: "https://www.youtube.com/watch?v=dQw4w9WgXcQ" },
  campamento: { image: "campamento.jpg", description: "Seña para campamento: mano que dibuja una tienda en el aire.", video: "https://www.youtube.com/watch?v=dQw4w9WgXcQ" },
  baño: { image: "bano.jpg", description: "Seña para baño: seña que indica necesidades fisiológicas (ver normativa local).", video: "https://www.youtube.com/watch?v=dQw4w9WgXcQ" },
  aventura: { image: "aventura.jpg", description: "Seña para aventura: gesto amplio de exploración con ambos brazos.", video: "https://www.youtube.com/watch?v=dQw4w9WgXcQ" },
  equipo: { image: "equipo.jpg", description: "Seña para equipo: manos unidas en círculo.", video: "https://www.youtube.com/watch?v=dQw4w9WgXcQ" },
  lider: { image: "lider.jpg", description: "Seña para líder: mano que señala hacia arriba con autoridad suave.", video: "https://www.youtube.com/watch?v=dQw4w9WgXcQ" },
  formar: { image: "formar.jpg", description: "Seña para formar: manos que marcan una fila imaginaria.", video: "https://www.youtube.com/watch?v=dQw4w9WgXcQ" },
  porfavor: { image: "porfavor.jpg", description: "Seña para por favor: mano en el pecho con movimiento circular.", video: "https://www.youtube.com/watch?v=dQw4w9WgXcQ" },
  ayuda: { image: "ayuda_auxilio.jpg", description: "Seña de auxilio/ayuda: gesto conocido por la comunidad, usar con prudencia.", video: "https://www.youtube.com/watch?v=dQw4w9WgXcQ" },
  "trabajo_en_equipo": { image: "trabajo_en_equipo.jpg", description: "Seña para trabajo en equipo: varias manos se unen y empujan hacia el centro.", video: "https://www.youtube.com/watch?v=dQw4w9WgXcQ" },
  silencio: { image: "silencio.jpg", description: "Seña para silencio: índice en los labios.", video: "https://www.youtube.com/watch?v=dQw4w9WgXcQ" }
};

function normalizeInput(s) {
  return s.trim().toLowerCase().replace(/\s+/g, "_");
}

export default function ChatbotSenas() {
  const [query, setQuery] = useState("");
  const [selected, setSelected] = useState(null);

  const suggestions = useMemo(() => {
    const q = normalizeInput(query);
    if (!q) return Object.keys(SENAS_DATA).slice(0, 8);
    return Object.keys(SENAS_DATA).filter(k => k.includes(q)).slice(0, 8);
  }, [query]);

  function handleSelect(key) {
    setSelected({ key, ...SENAS_DATA[key] });
    setQuery(key.replace(/_/g, " "));
  }

  function handleOpenVideo() {
    if (!selected || !selected.video) return;
    window.open(selected.video, "_blank", "noopener,noreferrer");
  }

  return (
    <div className="min-h-screen flex items-start justify-center p-6 bg-gray-50">
      <div className="w-full max-w-3xl bg-white shadow-md rounded-2xl p-6">
        <h1 className="text-2xl font-semibold mb-4">Chatbot de señas (glosario scout)</h1>

        <label className="block mb-2 text-sm">Escribe una palabra clave:</label>
        <input
          value={query}
          onChange={e => { setQuery(e.target.value); setSelected(null); }}
          onKeyDown={e => {
            if (e.key === "Enter") {
              const k = normalizeInput(query);
              if (SENAS_DATA[k]) handleSelect(k);
            }
          }}
          className="w-full p-3 border rounded-lg mb-2"
          placeholder="ej: hola, gracias, jugar..."
        />

        <div className="mb-4">
          {suggestions.length === 0 ? (
            <div className="text-sm text-gray-500">No hay sugerencias.</div>
          ) : (
            <div className="grid grid-cols-2 gap-2">
              {suggestions.map(s => (
                <button key={s} onClick={() => handleSelect(s)} className="text-left p-2 border rounded-md hover:bg-gray-50">
                  {s.replace(/_/g, " ")}
                </button>
              ))}
            </div>
          )}
        </div>

        <div className="border-t pt-4">
          {selected ? (
            <div className="flex flex-col md:flex-row gap-4 items-start">
              <div className="w-full md:w-1/3 flex-shrink-0">
                {/* Image: expects files in /public/senas/{image} */}
                <img
                  src={process.env.PUBLIC_URL + "/senas/" + selected.image}
                  alt={selected.key}
                  onError={(e) => { e.currentTarget.src = process.env.PUBLIC_URL + "/senas/placeholder.png"; }}
                  className="w-full h-auto rounded-md border"
                />
              </div>

              <div className="flex-1">
                <h2 className="text-xl font-medium mb-2">{selected.key.replace(/_/g, " ")}</h2>
                <p className="mb-4">{selected.description}</p>
                <div className="flex gap-2">
                  <a
                    className={`px-4 py-2 rounded-md border inline-block ${selected.video ? "bg-blue-600 text-white" : "opacity-60 pointer-events-none"}`}
                    onClick={(e) => { e.preventDefault(); handleOpenVideo(); }}
                    href={selected.video || "#"}
                    target="_blank"
                    rel="noreferrer"
                  >
                    Ver video
                  </a>

                  <button className="px-4 py-2 rounded-md border" onClick={() => { setSelected(null); setQuery(""); }}>
                    Limpiar
                  </button>
                </div>

                <div className="mt-4 text-sm text-gray-500">Si la imagen no aparece, sube el archivo con el nombre <code>{"/public/senas/" + selected.image}</code></div>
              </div>
            </div>
          ) : (
            <div className="text-gray-600">Selecciona una palabra o escribe y presiona Enter.</div>
          )}
        </div>

      </div>
    </div>
  );
}

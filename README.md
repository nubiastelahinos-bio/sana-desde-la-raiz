import React from "react";
import { motion } from "framer-motion";
import { Heart, Sparkles, Lightbulb, Leaf, Calendar, MessageCircle } from "lucide-react";
import { Button } from "@/components/ui/button";
import { Card, CardContent } from "@/components/ui/card";

/**
 * Landing page single-file component
 * - TailwindCSS + shadcn/ui
 * - Palette: teal/emerald + sand (easy to swap)
 * - Replace hrefs with your real links (WhatsApp, agenda, etc.)
 */

export default function BioreprogramacionLanding() {
  return (
    <div className="min-h-screen bg-[#fffdf8] text-slate-900">
      {/* NAV */}
      <header className="sticky top-0 z-30 backdrop-blur bg-white/70 border-b border-slate-200">
        <div className="max-w-6xl mx-auto px-4 py-3 flex items-center justify-between">
          <div className="flex items-center gap-2">
            <div className="w-8 h-8 rounded-2xl bg-teal-500/90 grid place-content-center shadow-sm">
              <Leaf className="w-5 h-5 text-white" />
            </div>
            <span className="font-semibold tracking-tight">Bioreprogramación</span>
          </div>
          <nav className="hidden md:flex items-center gap-6 text-sm">
            <a href="#que-es" className="hover:text-teal-700">¿Qué es?</a>
            <a href="#como-funciona" className="hover:text-teal-700">Cómo funciona</a>
            <a href="#sanar" className="hover:text-teal-700">Qué puedes sanar</a>
            <a href="#beneficios" className="hover:text-teal-700">Beneficios</a>
            <a href="#agenda" className="hover:text-teal-700">Agenda</a>
          </nav>
          <div className="flex items-center gap-2">
            <Button asChild className="bg-teal-600 hover:bg-teal-700 rounded-2xl px-4">
              <a href="#agenda"><Calendar className="w-4 h-4 mr-2"/>Agenda tu sesión</a>
            </Button>
          </div>
        </div>
      </header>

      {/* HERO */}
      <section className="relative overflow-hidden">
        <div className="absolute inset-0 bg-gradient-to-b from-teal-50/80 to-transparent" />
        <div className="max-w-6xl mx-auto px-4 py-20">
          <motion.div initial={{ opacity: 0, y: 10 }} animate={{ opacity: 1, y: 0 }} transition={{ duration: 0.6 }} className="grid md:grid-cols-2 gap-10 items-center">
            <div>
              <h1 className="text-4xl md:text-5xl font-semibold leading-tight tracking-tight">
                Descubre el <span className="text-teal-700">origen emocional</span> de lo que te está afectando
              </h1>
              <p className="mt-4 text-slate-600 text-lg">
                Libérate de bloqueos, miedos y patrones repetitivos con Bioreprogramación. Tu mente puede olvidar, <span className="font-medium">pero tu cuerpo no</span>.
              </p>
              <div className="mt-6 flex flex-wrap gap-3">
                <Button asChild className="bg-teal-600 hover:bg-teal-700 rounded-2xl px-5">
                  <a href="#agenda"><Calendar className="w-4 h-4 mr-2"/>Agendar sesión</a>
                </Button>
                <Button variant="outline" asChild className="rounded-2xl px-5">
                  <a href="#que-es">Saber más</a>
                </Button>
              </div>
              <div className="mt-4 text-sm text-slate-500 flex items-center gap-2">
                <Sparkles className="w-4 h-4"/> Sesiones online o presenciales
              </div>
            </div>
            <motion.div initial={{ opacity: 0, scale: 0.98 }} animate={{ opacity: 1, scale: 1 }} transition={{ duration: 0.6, delay: 0.1 }}>
              <Card className="rounded-3xl shadow-lg border-teal-100 bg-white/90">
                <CardContent className="p-6">
                  <div className="grid grid-cols-3 gap-4">
                    {[
                      { icon: <Heart className="w-5 h-5"/>, title: "Emoción", text: "Reconoce lo que sentiste y guardaste" },
                      { icon: <Lightbulb className="w-5 h-5"/>, title: "Claridad", text: "Identifica el origen real del conflicto" },
                      { icon: <Sparkles className="w-5 h-5"/>, title: "Liberación", text: "Suelta patrones que ya no necesitas" },
                    ].map((f, i) => (
                      <div key={i} className="rounded-2xl border border-slate-200 p-4 bg-white">
                        <div className="w-9 h-9 rounded-xl bg-teal-50 grid place-content-center mb-2 text-teal-700">{f.icon}</div>
                        <div className="font-medium">{f.title}</div>
                        <div className="text-sm text-slate-600">{f.text}</div>
                      </div>
                    ))}
                  </div>
                </CardContent>
              </Card>
            </motion.div>
          </motion.div>
        </div>
      </section>

      {/* ¿QUÉ ES? */}
      <section id="que-es" className="max-w-4xl mx-auto px-4 py-16">
        <h2 className="text-2xl md:text-3xl font-semibold tracking-tight">¿Qué es la Bioreprogramación?</h2>
        <p className="mt-4 text-slate-700 leading-relaxed">
          La <strong>Bioreprogramación</strong> es un proceso terapéutico que te ayuda a descubrir el verdadero <strong>origen emocional</strong> de lo que hoy te limita o te causa dolor. No trabaja solo con lo que <em>piensas</em> o <em>sientes</em>, sino también con lo que tu <strong>cuerpo recuerda</strong> y guarda en silencio, incluso si no eres consciente de ello.
        </p>
      </section>

      {/* CÓMO FUNCIONA */}
      <section id="como-funciona" className="bg-white border-y border-slate-200">
        <div className="max-w-6xl mx-auto px-4 py-16">
          <h2 className="text-2xl md:text-3xl font-semibold tracking-tight">Cómo funciona</h2>
          <p className="mt-3 text-slate-700 max-w-3xl">Cuando atraviesas una experiencia dolorosa —pérdida, rechazo, abandono, miedo— tu mente puede olvidarla… <span className="font-medium">pero tu cuerpo no</span>. Esa emoción queda atrapada y, con el tiempo, puede transformarse en síntomas, bloqueos o patrones que se repiten.</p>
          <div className="mt-8 grid md:grid-cols-3 gap-6">
            {[
              {
                title: "Identificar",
                text: "Encontramos el momento en que la emoción quedó grabada.",
              },
              {
                title: "Reconocer",
                text: "Nombramos lo que sentiste y no pudiste expresar.",
              },
              {
                title: "Liberar",
                text: "Soltamos la carga para que deje de afectarte.",
              },
            ].map((s, i) => (
              <Card key={i} className="rounded-3xl">
                <CardContent className="p-6">
                  <div className="text-sm font-medium text-teal-700">Paso {i + 1}</div>
                  <div className="text-lg font-semibold mt-1">{s.title}</div>
                  <p className="text-slate-600 mt-2">{s.text}</p>
                </CardContent>
              </Card>
            ))}
          </div>
        </div>
      </section>

      {/* QUÉ PUEDES SANAR */}
      <section id="sanar" className="max-w-6xl mx-auto px-4 py-16">
        <h2 className="text-2xl md:text-3xl font-semibold tracking-tight">¿Qué tipo de cosas puedes sanar?</h2>
        <div className="mt-6 grid md:grid-cols-2 lg:grid-cols-3 gap-4">
          {[
            "Relaciones que siempre terminan igual",
            "Síntomas o enfermedades sin explicación médica",
            "Ansiedad, tristeza o sensación de vacío",
            "Culpa, inseguridad, miedo al abandono",
            "Reacciones automáticas: enojo, autosabotaje, dependencia",
            "Patrones que se repiten una y otra vez",
          ].map((item, i) => (
            <div key={i} className="rounded-2xl border border-slate-200 bg-white p-4 text-slate-700">
              • {item}
            </div>
          ))}
        </div>
      </section>

      {/* BENEFICIOS */}
      <section id="beneficios" className="bg-gradient-to-b from-white to-teal-50/70 border-t border-slate-200">
        <div className="max-w-6xl mx-auto px-4 py-16">
          <h2 className="text-2xl md:text-3xl font-semibold tracking-tight">Beneficios</h2>
          <div className="mt-6 grid md:grid-cols-2 lg:grid-cols-5 gap-4">
            {[
              "Más claridad emocional",
              "Bienestar físico y mental",
              "Relaciones más sanas",
              "Libertad de patrones repetitivos",
              "Mayor conexión contigo mismo",
            ].map((b, i) => (
              <div key={i} className="rounded-2xl bg-white p-4 border border-teal-100 shadow-sm">
                {b}
              </div>
            ))}
          </div>
          <p className="mt-6 text-slate-600">“Es como encender la luz en el cuarto oscuro de tu historia… y ver, por fin, lo que te estaba afectando.”</p>
        </div>
      </section>

      {/* CTA / AGENDA */}
      <section id="agenda" className="max-w-4xl mx-auto px-4 py-20">
        <Card className="rounded-3xl border-teal-200 bg-white/90">
          <CardContent className="p-8 text-center">
            <h3 className="text-2xl font-semibold">Agenda tu primera sesión y empieza tu cambio hoy</h3>
            <p className="text-slate-600 mt-2">Online o presencial. Duración estimada 60–90 minutos.</p>
            <div className="mt-6 flex flex-wrap gap-3 justify-center">
              <Button asChild className="bg-teal-600 hover:bg-teal-700 rounded-2xl px-5">
                <a href="https://wa.me/0000000000" target="_blank" rel="noreferrer"><MessageCircle className="w-4 h-4 mr-2"/>WhatsApp</a>
              </Button>
              <Button variant="outline" asChild className="rounded-2xl px-5">
                <a href="mailto:contacto@tu-dominio.com?subject=Quiero%20agendar%20una%20sesión">Escríbeme por correo</a>
              </Button>
            </div>
          </CardContent>
        </Card>
      </section>

      {/* FOOTER */}
      <footer className="border-t border-slate-200">
        <div className="max-w-6xl mx-auto px-4 py-8 text-sm text-slate-500 flex flex-col md:flex-row items-center justify-between gap-2">
          <div>© {new Date().getFullYear()} Bioreprogramación. Todos los derechos reservados.</div>
          <div className="flex gap-4">
            <a href="#" className="hover:text-teal-700">Privacidad</a>
            <a href="#" className="hover:text-teal-700">Términos</a>
          </div>
        </div>
      </footer>
    </div>
  );
}

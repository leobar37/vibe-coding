---
title: Vibe Coding Talk
theme: default
colorSchema: dark
---

# Vibe Coding

La definición de "Vibe Coding" es expresar lo que quieres lograr usando un lenguaje sencillo y natural. La inteligencia artificial interpreta ese pensamiento y lo convierte automáticamente en código ejecutable, facilitando el desarrollo de software para todos.

<style>
.slidev-page {
  font-family: 'Comic Sans MS', cursive, sans-serif;
}
</style>

---

# La Base de Todo: El Prompt

Un buen prompt es la clave para obtener resultados precisos de la IA

<div class="flex justify-center">

```mermaid {scale: 0.70}
graph LR
    A["🎭 <b>ROLE</b><br/><small>Define quién es</small>"]
    B["📋 <b>TASK</b><br/><small>Qué hacer</small>"]
    C["📖 <b>CONTEXT</b><br/><small>Info relevante</small>"]
    D["📐 <b>FORMAT</b><br/><small>Cómo presentar</small>"]
    E["⚠️ <b>CONSTRAINTS</b><br/><small>Restricciones</small>"]
    
    A --> B
    B --> C
    C --> D
    D --> E
    
    style A fill:#2E3440,stroke:#88C0D0,stroke-width:3px,color:#ECEFF4
    style B fill:#2E3440,stroke:#A3BE8C,stroke-width:3px,color:#ECEFF4
    style C fill:#2E3440,stroke:#EBCB8B,stroke-width:3px,color:#ECEFF4
    style D fill:#2E3440,stroke:#B48EAD,stroke-width:3px,color:#ECEFF4
    style E fill:#2E3440,stroke:#BF616A,stroke-width:3px,color:#ECEFF4
```

</div>

---

# 📝 Ejemplo de un Buen Prompt

<div class="bg-gray-900 p-8 rounded-xl border-2 border-blue-400 m-4 text-gray-100">

**🎭 ROLE:** "Eres un desarrollador senior especializado en React y TypeScript"

**📋 TASK:** "Crea un hook personalizado para manejar el estado de un formulario"

**📖 CONTEXT:** "Es para una aplicación de e-commerce donde los usuarios completan sus datos de envío"

**📐 FORMAT:** "Usa TypeScript con tipos estrictos, incluye JSDoc y ejemplos de uso"

**⚠️ CONSTRAINTS:** "Debe ser reutilizable, no más de 150 líneas, sin dependencias externas"

</div>

---

# Vibe Coding vs Programación Responsable

<div class="grid grid-cols-2 gap-8 text-sm">

<div>

## 🎯 **Vibe Coding**
*"Construir sin revisar el código"*

<div class="bg-purple-900/30 p-4 rounded-lg border border-purple-500">

- **Accept All** siempre
- No leer los diffs
- Copy-paste errores sin comentar
- Código más allá de la comprensión
- **Perfecto para prototipos**

</div>

</div>

<div>

## 🏗️ **Desarrollo Profesional**
*"Usar IA como herramienta, no como sustituto"*

<div class="bg-green-900/30 p-4 rounded-lg border border-green-500">

- Revisar y entender el código
- Considerar rendimiento y seguridad  
- Mantener estándares de calidad
- **Regla de oro:** *Poder explicar cada línea*

</div>

</div>

</div>

<div v-click class="mt-8 text-center">

### 💡 **El Poder del Vibe Coding**
*Democratiza la programación - millones pueden crear herramientas personalizadas*

</div>

---

# 🧮 Ejemplo Práctico

<div class="text-center mt-16">

<div class="bg-gray-800 p-8 rounded-xl border border-blue-400 text-gray-100 text-xl max-w-4xl mx-auto">

**"Crea una calculadora web donde pueda ingresar el precio original de un producto, el porcentaje de descuento, y me diga cuánto voy a pagar. También que compare si es mejor una oferta de '3x2' vs un descuento del 30%"**

</div>

<div v-click class="mt-8 text-2xl">
🚀 **¡Veamos qué produce la IA!**
</div>

</div>

---

# 🎯 Resultado: Calculadora Interactiva

<div class="flex justify-center items-center h-full">
  <DiscountCalculator />
</div>

---

# 🔧 Ejemplo: Prompt Profesional

<div class="bg-gray-800 p-4 rounded-lg border border-orange-400 text-gray-100 text-sm max-w-5xl mx-auto overflow-y-auto max-h-96">

**Implementa un sistema de notificaciones en tiempo real en la aplicación Next.js 14 existente.**

**Estructura de archivos:**
- Crea el archivo `src/stores/NotificationStore.ts` con el store MobX
- En la carpeta `src/components/notifications/` crear:
  - `NotificationToast.tsx` - componente individual de toast
  - `NotificationContainer.tsx` - contenedor principal
  - `NotificationBell.tsx` - ícono con contador en header
- Modifica el archivo `src/app/layout.tsx` para incluir NotificationContainer
- En la carpeta `src/hooks/` crear `useNotifications.ts`
- Actualiza el archivo `src/types/notification.ts` con las interfaces TypeScript

**Integración específica:**
1. En `NotificationStore.ts` implementar MobX observable con métodos addNotification, markAsRead
2. En `useNotifications.ts` conectar WebSocket listener y cleanup
3. Modificar el componente existente en `src/components/Header.tsx` para incluir NotificationBell
4. En `NotificationContainer.tsx` renderizar toasts con Framer Motion
5. Actualizar `src/app/globals.css` con estilos para toast positioning

**Persistencia:** usar localStorage en el store para mantener notificaciones no leídas entre sesiones.

</div>

---

# ⚠️ Riesgos del Vibe Coding Irresponsable

<div class="grid grid-cols-2 gap-6 mt-8">

<div class="bg-green-900/30 p-4 rounded-lg border border-green-500">

## ✅ **Cuándo SÍ usarlo**

- 🏠 **Proyectos personales**
- 🧪 **Prototipos de bajo riesgo** 
- 🎮 **Herramientas experimentales**
- 📱 **Apps sin datos sensibles**

<div class="text-xs text-green-300 mt-2">
*Pregúntate: ¿Qué daño podría causar si tiene errores?*
</div>

</div>

<div class="bg-red-900/30 p-4 rounded-lg border border-red-500">

## ❌ **Cuándo NO usarlo**

- 🏢 **Software empresarial**
- 💳 **Aplicaciones con pagos**
- 🏥 **Sistemas críticos**
- 👥 **Herramientas para otros usuarios**

<div class="text-xs text-red-300 mt-2">
*¿Alguien podría sufrir daño económico o reputacional?*
</div>

</div>

</div>

---

# 🔒 Riesgos de Seguridad

<div class="space-y-3 mt-6">

<div class="bg-yellow-900/30 p-3 rounded border border-yellow-500">

### 🔑 **Secretos**
- **Riesgo:** API keys expuestas
- **Solución:** Entender antes de "Accept All"

</div>

<div class="bg-purple-900/30 p-3 rounded border border-purple-500">

### 🛡️ **Datos Privados**
- **Riesgo:** Filtración de información
- **Solución:** Precaución con datos sensibles

</div>

<div class="bg-blue-900/30 p-3 rounded border border-blue-500">

### 🌐 **APIs Externas**
- **Riesgo:** Sobrecarga de servicios
- **Solución:** Usar sandboxes

</div>

</div>

---

# 💰 Riesgos Económicos y Colaboración

<div class="grid grid-cols-2 gap-6 mt-8">

<div class="bg-orange-900/30 p-4 rounded-lg border border-orange-500">

## 💸 **Costos Inesperados**

<div class="text-sm space-y-2">

- ⚡ **APIs sin límites de facturación**
- 📊 **Servicios de uso por volumen**
- 🔄 **Bucles infinitos costosos**

</div>

<div class="bg-red-600 p-2 rounded mt-3 text-xs">
**Horror Story:** Función sin límites = Miles de dólares en charges
</div>

</div>

<div class="bg-cyan-900/30 p-4 rounded-lg border border-cyan-500">

## 👥 **Antes de Compartir**

<div class="text-sm space-y-2">

- 🔍 **Verificación con expertos**
- 🧪 **Testing exhaustivo**
- 📋 **Revisión de código**

</div>

<div class="bg-cyan-600 p-2 rounded mt-3 text-xs">
**Recomendación:** "Verificación de vibra" antes de publicar
</div>

</div>

</div>

---

# 🌟 Sé un Vibe Coder Responsable

<div class="grid grid-cols-2 gap-6 mt-8">

<div>

## 🧠 **Control del Entendimiento**

<div class="bg-indigo-900/30 p-4 rounded-lg border border-indigo-400 space-y-3">

<div class="text-sm">
💡 **Nunca dejes que vaya más allá de tu entendimiento**
</div>

<div class="text-sm">
⏸️ **Si esto pasa: PARA y usa la IA para aprender**
</div>

<div class="text-sm">
⚖️ **Evita sobreingeniería y código innecesario**
</div>

</div>

</div>

<div>

## 💬 **Es una Conversación**

<div class="bg-emerald-900/30 p-4 rounded-lg border border-emerald-400 space-y-3">

<div class="text-sm">
🔄 **El primer resultado rara vez es el final**
</div>

<div class="text-sm">
✨ **Pide mejoras: "refactoriza", "simplifica", "hazlo mejor"**
</div>

<div class="text-sm">
🎯 **Un mal resultado inicial es un punto de partida**
</div>

</div>

</div>

</div>

<div class="mt-8 text-center">
<div class="bg-gradient-to-r from-blue-600 to-purple-600 p-4 rounded-xl text-white font-bold text-lg">
🚀 La IA no se frustra ni se aburre - ¡Úsalo a tu favor!
</div>
</div>

---

# 📚 Conceptos

---

# 💬 Tipos de Mensaje

<div class="grid grid-cols-3 gap-6 mt-12">

<div class="bg-blue-900/30 p-6 rounded-xl border border-blue-400 text-center">

## 👤 **User**

<div class="text-sm text-gray-300 mt-4">
El mensaje que envías tú
</div>

<div class="bg-blue-600 p-3 rounded-lg mt-4 text-xs">
"Crea una función que calcule el área de un círculo"
</div>

</div>

<div class="bg-green-900/30 p-6 rounded-xl border border-green-400 text-center">

## 🤖 **Assistant**

<div class="text-sm text-gray-300 mt-4">
La respuesta de la IA
</div>

<div class="bg-green-600 p-3 rounded-lg mt-4 text-xs">
```js
function calcularArea(radio) {
  return Math.PI * radio ** 2;
}
```
</div>

</div>

<div class="bg-purple-900/30 p-6 rounded-xl border border-purple-400 text-center">

## ⚙️ **System**

<div class="text-sm text-gray-300 mt-4">
Instrucciones de comportamiento
</div>

<div class="bg-purple-600 p-3 rounded-lg mt-4 text-xs">
"Eres un experto en JavaScript. Responde con código limpio y ejemplos."
</div>

</div>

</div>

---

# 🔧 Tipos Avanzados

<div class="grid grid-cols-2 gap-8 mt-16">

<div class="bg-orange-900/30 p-6 rounded-xl border border-orange-400 text-center">

## 🔧 **Tool**

<div class="text-sm text-gray-300 mt-4">
Resultado de herramientas
</div>

<div class="bg-orange-600 p-3 rounded-lg mt-4 text-xs">
"Archivo creado: app.js"
</div>

</div>

<div class="bg-cyan-900/30 p-6 rounded-xl border border-cyan-400 text-center">

## 📞 **Function Call**

<div class="text-sm text-gray-300 mt-4">
IA ejecuta herramientas
</div>

<div class="bg-cyan-600 p-3 rounded-lg mt-4 text-xs">
`writeFile("app.js", content)`
</div>

</div>

</div>

---

# 📋 Estructura JSON de Mensajes

```json {all|3-6|7-10|11-17|18-24}
{
  "messages": [
    {
      "role": "system",
      "content": "Eres un experto programador"
    },
    {
      "role": "user",
      "content": "Crea una función para calcular área"
    },
    {
      "role": "assistant",
      "content": null,
      "tool_calls": [{
        "id": "call_abc123",
        "type": "function",
        "function": {"name": "writeFile", "arguments": "{\"filename\": \"area.js\", \"content\": \"function calcularArea(radio) { return Math.PI * radio ** 2; }\"}"}
      }]
    },
    {
      "role": "tool",
      "tool_call_id": "call_abc123",
      "name": "writeFile",
      "content": "Archivo creado exitosamente"
    }
  ]
}
```

---

# 🔌 ¿Qué es MCP?

<div class="bg-gray-800 p-2 rounded-lg border border-cyan-400 text-center mb-3">
<h2 class="text-sm font-bold text-cyan-400 mb-1">Model Context Protocol</h2>
<p class="text-xs text-gray-200">Protocolo que convierte datos externos en **tools** para LLMs</p>
</div>

<div class="flex justify-center">

```mermaid {scale: 0.5}
graph TD
    A["🏪 MCP Server"] 
    B["🤖 Claude"]
    C["🧠 GPT"]
    
    A --> B
    A --> C
    
    style A fill:#1a365d,stroke:#3182ce,stroke-width:3px,color:#e2e8f0
    style B fill:#2d3748,stroke:#68d391,stroke-width:2px,color:#e2e8f0
    style C fill:#2d3748,stroke:#68d391,stroke-width:2px,color:#e2e8f0
```

</div>

<div class="mt-3 bg-orange-900/30 p-2 rounded-lg border border-orange-400">
<h3 class="font-bold text-orange-300 mb-1 text-center text-sm">🔗 **Relación con Tools**</h3>
<div class="text-xs text-gray-300 text-center">
<strong>MCP Server</strong> → <strong>tools</strong> → <strong>Function calls</strong>
</div>
</div>

---

# 🛠️ Ejemplos de Servidores MCP

<div class="grid grid-cols-2 gap-4 mt-6">

<div class="space-y-3">

<div class="bg-blue-900/30 p-2 rounded-lg border border-blue-400">
<h3 class="font-bold text-blue-300 mb-1 text-sm">📂 **Archivos**</h3>
<ul class="text-xs text-gray-300 space-y-1">
<li>• Leer/escribir</li>
<li>• Buscar</li>
</ul>
</div>

<div class="bg-green-900/30 p-2 rounded-lg border border-green-400">
<h3 class="font-bold text-green-300 mb-1 text-sm">🌐 **APIs Web**</h3>
<ul class="text-xs text-gray-300 space-y-1">
<li>• GitHub</li>
<li>• Google Drive</li>
</ul>
</div>

<div class="bg-purple-900/30 p-2 rounded-lg border border-purple-400">
<h3 class="font-bold text-purple-300 mb-1 text-sm">🗄️ **Bases de Datos**</h3>
<ul class="text-xs text-gray-300 space-y-1">
<li>• PostgreSQL</li>
<li>• MongoDB</li>
</ul>
</div>

</div>

<div class="space-y-3">

<div class="bg-yellow-900/30 p-2 rounded-lg border border-yellow-400">
<h3 class="font-bold text-yellow-300 mb-1 text-sm">🔧 **Dev Tools**</h3>
<ul class="text-xs text-gray-300 space-y-1">
<li>• Docker</li>
<li>• CI/CD</li>
</ul>
</div>

<div class="bg-red-900/30 p-2 rounded-lg border border-red-400">
<h3 class="font-bold text-red-300 mb-1 text-sm">🏢 **Empresariales**</h3>
<ul class="text-xs text-gray-300 space-y-1">
<li>• CRM (Salesforce)</li>
<li>• ERP systems</li>
</ul>
</div>

<div class="bg-cyan-900/30 p-2 rounded-lg border border-cyan-400">
<h3 class="font-bold text-cyan-300 mb-1 text-sm">🎯 **Personalizados**</h3>
<ul class="text-xs text-gray-300 space-y-1">
<li>• E-commerce APIs</li>
<li>• IoT devices</li>
</ul>
</div>

</div>

</div>

---

# 🤖 ¿Qué es un Agente de IA?

<div class="bg-gray-800 p-6 rounded-lg border border-blue-400 text-center mb-6">
<h2 class="text-lg font-bold text-blue-400 mb-3">Definición</h2>
<p class="text-sm text-gray-200">Un <strong>agente de IA</strong> es un sistema que puede <strong>percibir</strong> su entorno, <strong>tomar decisiones</strong> y <strong>ejecutar acciones</strong> de forma autónoma para alcanzar objetivos específicos</p>
</div>

<div class="grid grid-cols-3 gap-6 mt-8">

<div class="bg-green-900/30 p-4 rounded-lg border border-green-400 text-center">
<div class="text-4xl mb-3">👁️</div>
<h3 class="font-bold text-green-300 mb-2">Percibe</h3>
<p class="text-xs text-gray-300">Lee código, archivos, errores, contexto del proyecto</p>
</div>

<div class="bg-purple-900/30 p-4 rounded-lg border border-purple-400 text-center">
<div class="text-4xl mb-3">🧠</div>
<h3 class="font-bold text-purple-300 mb-2">Decide</h3>
<p class="text-xs text-gray-300">Analiza problemas, planifica soluciones, evalúa opciones</p>
</div>

<div class="bg-orange-900/30 p-4 rounded-lg border border-orange-400 text-center">
<div class="text-4xl mb-3">⚡</div>
<h3 class="font-bold text-orange-300 mb-2">Actúa</h3>
<p class="text-xs text-gray-300">Escribe código, ejecuta comandos, modifica archivos</p>
</div>

</div>

---

# 🛠️ Herramientas para Vibe Coding

<div class="grid grid-cols-3 gap-4 mt-8">

<a href="https://cursor.com" class="bg-purple-900/30 p-4 rounded-lg border border-purple-400 text-center block hover:bg-purple-800/30 transition-colors">
<div class="text-3xl mb-2">🌊</div>
<h3 class="font-bold text-purple-300 mb-1">Cursor</h3>
<p class="text-xs text-gray-400">IDE con IA integrada</p>
</a>

<a href="https://github.com/features/copilot" class="bg-blue-900/30 p-4 rounded-lg border border-blue-400 text-center block hover:bg-blue-800/30 transition-colors">
<div class="text-3xl mb-2">🐙</div>
<h3 class="font-bold text-blue-300 mb-1">GitHub Copilot</h3>
<p class="text-xs text-gray-400">Asistente de código IA</p>
</a>

<a href="https://replit.com" class="bg-orange-900/30 p-4 rounded-lg border border-orange-400 text-center block hover:bg-orange-800/30 transition-colors">
<div class="text-3xl mb-2">🔥</div>
<h3 class="font-bold text-orange-300 mb-1">Replit</h3>
<p class="text-xs text-gray-400">Plataforma colaborativa</p>
</a>

<a href="https://cline.bot" class="bg-green-900/30 p-4 rounded-lg border border-green-400 text-center block hover:bg-green-800/30 transition-colors">
<div class="text-3xl mb-2">🎯</div>
<h3 class="font-bold text-green-300 mb-1">Cline</h3>
<p class="text-xs text-gray-400">Agente local VS Code</p>
</a>

<a href="https://www.anthropic.com/claude-code" class="bg-cyan-900/30 p-4 rounded-lg border border-cyan-400 text-center block hover:bg-cyan-800/30 transition-colors">
<div class="text-3xl mb-2">🤖</div>
<h3 class="font-bold text-cyan-300 mb-1">Claude Code</h3>
<p class="text-xs text-gray-400">CLI experimental</p>
</a>

<a href="https://windsurf.com" class="bg-indigo-900/30 p-4 rounded-lg border border-indigo-400 text-center block hover:bg-indigo-800/30 transition-colors">
<div class="text-3xl mb-2">🌪️</div>
<h3 class="font-bold text-indigo-300 mb-1">Windsurf</h3>
<p class="text-xs text-gray-400">IDE con agente IA</p>
</a>

</div>

---

# 🍰 Ejemplo: Torta de Chocolate

<div class="text-center mt-16">

<div class="bg-gray-800 p-8 rounded-xl border border-yellow-400 text-gray-100 text-xl max-w-4xl mx-auto">

**"Crea una aplicación web interactiva que me muestre paso a paso cómo cocinar una torta de chocolate. Incluye un timer para cada paso, una lista de compras, y la posibilidad de marcar cada ingrediente cuando lo agregue"**

</div>

<div v-click class="mt-8 text-2xl">
🍫 **¡De la idea al código!**
</div>

</div>

---

# 🥄 Ingredientes de la Torta

<div class="grid grid-cols-2 gap-8 mt-8">

<div class="bg-amber-900/30 p-6 rounded-xl border border-amber-400">

## 🍫 **Ingredientes Secos**

<div class="space-y-2 text-sm">

- <span v-click="1">2 tazas de harina</span>
- <span v-click="2">1¾ tazas de azúcar</span>
- <span v-click="3">¾ taza de cacao en polvo</span>
- <span v-click="4">2 cdtas de polvo de hornear</span>
- <span v-click="5">1 cdta de bicarbonato</span>
- <span v-click="6">1 cdta de sal</span>

</div>

</div>

<div class="bg-blue-900/30 p-6 rounded-xl border border-blue-400">

## 🥛 **Ingredientes Húmedos**

<div class="space-y-2 text-sm">

- <span v-click="7">2 huevos</span>
- <span v-click="8">1 taza de leche</span>
- <span v-click="9">½ taza de aceite</span>
- <span v-click="10">2 cdtas de vainilla</span>
- <span v-click="11">1 taza de agua caliente</span>

</div>

</div>

</div>

<div v-click="12" class="mt-8 text-center">

### 🔥 **Temperatura del horno: 180°C**

</div>

---

# 👨‍🍳 Pasos de Preparación

<div class="space-y-4 mt-8">

<div v-click="1" class="bg-green-900/30 p-4 rounded-lg border border-green-400">
<div class="flex items-center gap-3">
<span class="text-2xl">1️⃣</span>
<span class="font-bold text-green-300">Precalentar el horno</span>
<span class="text-xs bg-green-600 px-2 py-1 rounded">⏱️ 15 min</span>
</div>
<div class="text-sm text-gray-300 mt-2">Precalentar a 180°C y engrasar dos moldes redondos</div>
</div>

<div v-click="2" class="bg-purple-900/30 p-4 rounded-lg border border-purple-400">
<div class="flex items-center gap-3">
<span class="text-2xl">2️⃣</span>
<span class="font-bold text-purple-300">Mezclar ingredientes secos</span>
<span class="text-xs bg-purple-600 px-2 py-1 rounded">⏱️ 5 min</span>
</div>
<div class="text-sm text-gray-300 mt-2">Combinar harina, azúcar, cacao, polvo de hornear, bicarbonato y sal</div>
</div>

<div v-click="3" class="bg-blue-900/30 p-4 rounded-lg border border-blue-400">
<div class="flex items-center gap-3">
<span class="text-2xl">3️⃣</span>
<span class="font-bold text-blue-300">Agregar ingredientes húmedos</span>
<span class="text-xs bg-blue-600 px-2 py-1 rounded">⏱️ 3 min</span>
</div>
<div class="text-sm text-gray-300 mt-2">Batir huevos, leche, aceite y vainilla. Incorporar a los secos</div>
</div>

<div v-click="4" class="bg-orange-900/30 p-4 rounded-lg border border-orange-400">
<div class="flex items-center gap-3">
<span class="text-2xl">4️⃣</span>
<span class="font-bold text-orange-300">Agregar agua caliente</span>
<span class="text-xs bg-orange-600 px-2 py-1 rounded">⏱️ 2 min</span>
</div>
<div class="text-sm text-gray-300 mt-2">Incorporar agua caliente gradualmente (la masa queda líquida)</div>
</div>

<div v-click="5" class="bg-red-900/30 p-4 rounded-lg border border-red-400">
<div class="flex items-center gap-3">
<span class="text-2xl">5️⃣</span>
<span class="font-bold text-red-300">Hornear</span>
<span class="text-xs bg-red-600 px-2 py-1 rounded">⏱️ 30-35 min</span>
</div>
<div class="text-sm text-gray-300 mt-2">Hornear hasta que un palillo salga limpio</div>
</div>

</div>

---

# 💡 Resultado: App de Cocina Interactiva

<div class="bg-gray-800 p-6 rounded-xl border border-green-400 text-gray-100 mt-8">

## ✨ **Características de la App**

<div class="grid grid-cols-2 gap-6 mt-4 text-sm">

<div>

### 📱 **Funcionalidades**
- ✅ Lista de ingredientes interactiva
- ⏱️ Timer automático por cada paso
- 📋 Lista de compras generada
- 🎯 Marcado de progreso en tiempo real
- 🔔 Notificaciones de tiempo

</div>

<div>

### 🎨 **Interfaz**
- 📱 Diseño responsive para móvil
- 🌙 Modo oscuro por defecto
- 🍫 Tema chocolate con colores cálidos
- 📏 Layout optimizado para cocina
- 👆 Botones grandes para dedos sucios

</div>

</div>

</div>

<div v-click class="mt-6 text-center">

### 🚀 **¡Del prompt a la app en minutos!**

<div class="text-sm text-gray-400 mt-2">
*Esto es el poder del Vibe Coding aplicado a tareas cotidianas*
</div>

</div>

---

# 🔧 Tecnologías Implementadas

<div class="grid grid-cols-3 gap-6 mt-8">

<div class="bg-cyan-900/30 p-4 rounded-lg border border-cyan-400">
<div class="text-3xl text-center mb-3">⚛️</div>
<h3 class="font-bold text-cyan-300 text-center mb-2">React + Hooks</h3>
<ul class="text-xs text-gray-300 space-y-1">
<li>• useState para ingredientes</li>
<li>• useEffect para timers</li>
<li>• Componentes funcionales</li>
</ul>
</div>

<div class="bg-green-900/30 p-4 rounded-lg border border-green-400">
<div class="text-3xl text-center mb-3">🎨</div>
<h3 class="font-bold text-green-300 text-center mb-2">CSS Moderno</h3>
<ul class="text-xs text-gray-300 space-y-1">
<li>• CSS Grid & Flexbox</li>
<li>• Variables CSS</li>
<li>• Animaciones suaves</li>
</ul>
</div>

<div class="bg-purple-900/30 p-4 rounded-lg border border-purple-400">
<div class="text-3xl text-center mb-3">📱</div>
<h3 class="font-bold text-purple-300 text-center mb-2">PWA Ready</h3>
<ul class="text-xs text-gray-300 space-y-1">
<li>• Service Worker</li>
<li>• Offline support</li>
<li>• App installable</li>
</ul>
</div>

</div>

<div class="mt-8 bg-yellow-900/30 p-4 rounded-lg border border-yellow-400">

### 🎯 **Ejemplo de Prompt Específico**

<div class="bg-gray-800 p-3 rounded text-xs text-gray-300 mt-3">
"Agrega una función de notas donde pueda escribir observaciones mientras cocino, como 'la masa quedó muy espesa' o 'próxima vez usar menos azúcar'. Que se guarden en localStorage y se muestren como tips la próxima vez que use la receta"
</div>

</div>


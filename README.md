<div align="center">
  <img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:0F172A,50:1E3A8A,100:0EA5E9&height=200&section=header&text=Jos%C3%A9%20Villanueva&fontSize=42&fontColor=F8FAFC&fontAlignY=38&desc=Product%20Engineer%20%E2%80%A2%20Full-Stack%20AI-Native%20%E2%80%A2%20Next.js%20%C2%B7%20React%20%C2%B7%20PostgreSQL&descAlignY=63&descSize=14" alt="Banner José Villanueva" />
</div>

<div align="center">
  <a href="https://linkedin.com/in/jose-villanueva-colonia" target="_blank">
    <img src="https://img.shields.io/badge/LinkedIn-0F172A?style=for-the-badge&logo=linkedin&logoColor=38BDF8" alt="LinkedIn" />
  </a>
  <a href="mailto:villanuevacoloniaj@gmail.com">
    <img src="https://img.shields.io/badge/Email-0F172A?style=for-the-badge&logo=gmail&logoColor=F87171" alt="Email" />
  </a>
  <img src="https://img.shields.io/badge/Per%C3%BA%20(UTC--5)-Remoto-0F172A?style=for-the-badge&logo=googlemaps&logoColor=38BDF8" alt="Perú UTC-5 Remoto" />
  <img src="https://img.shields.io/badge/Disponible-Pr%C3%A1cticas%20%2F%20Junior-059669?style=for-the-badge" alt="Disponible para prácticas y roles junior" />
</div>

<br />

### Perfil Técnico

**Product Engineer y Desarrollador Web Full-Stack (AI-Native)** enfocado en construir productos de punta a punta con **Next.js, React, Angular, TypeScript y PostgreSQL (Supabase)**. Priorizo la arquitectura que hace confiable a una aplicación en producción: modelado relacional, seguridad a nivel de fila (**RLS**), concurrencia transaccional (`SELECT FOR UPDATE`), operación offline-first, integración práctica de **LLMs con tools y guardrails**, pruebas automatizadas y **CI/CD**.

<br />

<table>
  <tr>
    <td width="33%" valign="top">
      <h4 align="center">Producto &amp; Frontend</h4>
      <p align="center">
        Aplicaciones web modernas con <b>Next.js 16</b> (App Router, Server Actions), <b>React 19</b>, <b>Angular 22</b>, <b>TypeScript</b> y <b>Tailwind CSS v4</b>, orientadas a UX clara y operación offline-first.
      </p>
    </td>
    <td width="33%" valign="top">
      <h4 align="center">Datos &amp; Seguridad</h4>
      <p align="center">
        Arquitectura en <b>PostgreSQL (Supabase)</b> con políticas <b>RLS</b>, <b>RBAC</b>, triggers, Edge Functions y control de concurrencia mediante RPCs <code>FOR UPDATE</code>.
      </p>
    </td>
    <td width="33%" valign="top">
      <h4 align="center">IA Aplicada &amp; Calidad</h4>
      <p align="center">
        Asistentes con <b>LLMs</b> (tools RBAC, guardrails y fallback multi-proveedor), pruebas automatizadas (<b>Vitest</b> / Node Test) y pipelines <b>CI/CD</b> en GitHub Actions.
      </p>
    </td>
  </tr>
</table>

<br />

### Proyectos Destacados

<table>
  <tr>
    <td colspan="2" valign="top">
      <h4>Stockia WMS — Plataforma SaaS B2B de Inventario, Compras y Punto de Venta (POS)</h4>
      <p><i>Proyecto Insignia · Producto Full-Stack Multi-Sede · 2026</i></p>
      <p>
        Sistema SaaS B2B multi-tenant para comercios y ferreterías en Perú, construido con <b>Next.js 16 (App Router)</b>, <b>React 19</b>, <b>TypeScript</b>, <b>Zod</b> y <b>PostgreSQL (Supabase)</b>.
      </p>
      <ul>
        <li><b>Base de datos y concurrencia:</b> 19 tablas en migraciones, 45 políticas RLS, 20 triggers, 16 funciones SQL y 30 índices; stock y ventas protegidos mediante RPCs con bloqueo pesimista (<code>FOR UPDATE</code>) y RBAC en 3 capas (<code>admin</code>, <code>almacenero</code>, <code>vendedor</code>).</li>
        <li><b>Asistente IA agéntico:</b> 6 tools de solo lectura validadas por rol, guardrails contra consultas fuera de dominio, prompts aislados sin PII y triple fallback automático (<b>Google GenAI → Groq → determinístico local</b>).</li>
        <li><b>Operación real y calidad:</b> POS offline con cola idempotente en <b>IndexedDB</b>, Kardex 13.1, conteo ciego, FEFO, e-POD, XML UBL 2.1 (SHA-256) y QR SUNAT local, pagos <b>Culqi</b> en sandbox, respaldos SHA-256, <b>32 pruebas en Vitest</b> y CI/CD en GitHub Actions.</li>
      </ul>
      <p>
        <img src="https://img.shields.io/badge/Next.js%2016-0F172A?style=flat-square&logo=nextdotjs&logoColor=white" />
        <img src="https://img.shields.io/badge/React%2019-0F172A?style=flat-square&logo=react&logoColor=61DAFB" />
        <img src="https://img.shields.io/badge/TypeScript-0F172A?style=flat-square&logo=typescript&logoColor=3178C6" />
        <img src="https://img.shields.io/badge/Supabase%20%C2%B7%20RLS-0F172A?style=flat-square&logo=supabase&logoColor=3ECF8E" />
        <img src="https://img.shields.io/badge/Google%20GenAI%20%2F%20Groq-0F172A?style=flat-square&logo=googlegemini&logoColor=38BDF8" />
        <img src="https://img.shields.io/badge/IndexedDB-0F172A?style=flat-square" />
        <img src="https://img.shields.io/badge/Vitest%20%C2%B7%20CI%2FCD-0F172A?style=flat-square&logo=vitest&logoColor=6E9F18" />
      </p>
      <p>
        <a href="https://github.com/VillanuevaJose/stockia-wms">
          <img src="https://img.shields.io/badge/Ver%20Repositorio-1E3A8A?style=flat-square&logo=github&logoColor=white" alt="Repositorio Stockia WMS" />
        </a>
      </p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h4>Truekly — Plataforma Web de Trueque C2C</h4>
      <p><i>Producto Web Full-Stack · Proyecto Propio · 2026</i></p>
      <p>
        Plataforma C2C de intercambio vecinal construida con <b>React 19</b>, <b>Vite 8</b>, <b>TypeScript</b>, <b>Tailwind v4</b> y <b>Supabase</b>.
      </p>
      <ul>
        <li><b>Identidad y seguridad:</b> registro multipaso con consulta DNI (RENIEC) vía Vercel Serverless Function con <i>rate limiting</i> y validación <code>Sec-Fetch-Site</code>, más OTP en Edge Function (SHA-256 en tiempo constante).</li>
        <li><b>Realtime y transacciones:</b> chat P2P y notificaciones en vivo (<b>Supabase Realtime</b>), handshake mutuo 2/2 vía RPC ACID (<code>SELECT FOR UPDATE</code>) y panel de moderación con RBAC.</li>
        <li><b>Datos y calidad:</b> 24 tablas en PostgreSQL con políticas RLS y 21 índices, <b>22 pruebas</b> con Node Test Runner, <code>oxlint</code> y CI/CD en GitHub Actions.</li>
      </ul>
      <p>
        <img src="https://img.shields.io/badge/React%2019-0F172A?style=flat-square&logo=react&logoColor=61DAFB" />
        <img src="https://img.shields.io/badge/Vite%208-0F172A?style=flat-square&logo=vite&logoColor=A78BFA" />
        <img src="https://img.shields.io/badge/TypeScript-0F172A?style=flat-square&logo=typescript&logoColor=3178C6" />
        <img src="https://img.shields.io/badge/Supabase%20Realtime-0F172A?style=flat-square&logo=supabase&logoColor=3ECF8E" />
        <img src="https://img.shields.io/badge/CI%2FCD-0F172A?style=flat-square&logo=githubactions&logoColor=38BDF8" />
      </p>
      <p>
        <a href="https://github.com/VillanuevaJose/truekly">
          <img src="https://img.shields.io/badge/Ver%20Repositorio-1E3A8A?style=flat-square&logo=github&logoColor=white" alt="Repositorio Truekly" />
        </a>
      </p>
    </td>
    <td width="50%" valign="top">
      <h4>Sistema de Gestión de Obras y Valorizaciones</h4>
      <p><i>Constructora Atlanta E.I.R.L. · Cliente Real · Equipo Scrum (4) · 2026</i></p>
      <p>
        Sistema web de <b>7 módulos</b> (valorizaciones versionadas, Curva S, calendario valorizado, mano de obra, cartas de fianza, ficha técnica y RBAC) diseñado para reemplazar controles manuales en Excel.
      </p>
      <ul>
        <li><b>Rol y gestión:</b> levantamiento de requerimientos con cliente real, coordinación bajo marco Scrum y documentación técnica/funcional completa.</li>
        <li><b>Arquitectura documentada:</b> modelo entidad-relación sobre PostgreSQL (<b>20 tablas, 50 políticas RLS, 26 triggers, 11 funciones SQL</b> y auditoría), bloqueando autoaprobaciones en BD.</li>
        <li><b>Stack del proyecto:</b> Angular 22 (patrón DAO), Google OAuth con hook en Postgres, exportación Excel (<code>.xlsx</code>), respaldos <code>pg_dump</code> y <b>38 pruebas en Vitest</b>.</li>
      </ul>
      <p>
        <img src="https://img.shields.io/badge/Angular%2022-0F172A?style=flat-square&logo=angular&logoColor=F87171" />
        <img src="https://img.shields.io/badge/TypeScript-0F172A?style=flat-square&logo=typescript&logoColor=3178C6" />
        <img src="https://img.shields.io/badge/PostgreSQL%20%C2%B7%2050%20RLS-0F172A?style=flat-square&logo=postgresql&logoColor=60A5FA" />
        <img src="https://img.shields.io/badge/Vitest-0F172A?style=flat-square&logo=vitest&logoColor=6E9F18" />
        <img src="https://img.shields.io/badge/Scrum-0F172A?style=flat-square" />
      </p>
      <p><sub>🔒 Repositorio privado por acuerdo con cliente</sub></p>
    </td>
  </tr>
</table>

<div align="right">
  <a href="https://github.com/VillanuevaJose?tab=repositories">Explorar todos los repositorios →</a>
</div>

<br />

### Stack Tecnológico

<table>
  <tr>
    <td width="28%"><b>Frontend</b></td>
    <td>
      <img src="https://skillicons.dev/icons?i=nextjs,react,angular,ts,js,vite,tailwind,bootstrap,html,css" alt="Frontend Stack" />
    </td>
  </tr>
  <tr>
    <td><b>Backend &amp; Datos</b></td>
    <td>
      <img src="https://skillicons.dev/icons?i=postgres,supabase,nodejs" alt="Backend y Datos" /><br />
      <sub>Row Level Security (RLS) · Triggers &amp; RPCs SQL (<code>FOR UPDATE</code>) · Edge &amp; Serverless Functions · Realtime · IndexedDB · APIs REST</sub>
    </td>
  </tr>
  <tr>
    <td><b>IA, Calidad &amp; DevOps</b></td>
    <td>
      <img src="https://skillicons.dev/icons?i=vitest,githubactions,git,github,vercel,figma" alt="Calidad y DevOps" /><br />
      <sub>Google GenAI &amp; Groq API (Tools, Guardrails, Fallback) · Zod · Node Test Runner · ESLint · oxlint · ExcelJS · Scrum</sub>
    </td>
  </tr>
</table>

<br />

### Formación & Credenciales

<table>
  <tr>
    <td width="50%" valign="top">
      <b>Educación</b><br />
      Universidad Tecnológica del Perú (UTP)<br />
      <sub>Ingeniería de Sistemas e Informática · 8.º ciclo (2023 – 2028)</sub>
    </td>
    <td width="50%" valign="top">
      <b>Certificaciones Destacadas</b>
      <ul>
        <li>Microsoft Applied Skills: AI Research Agents</li>
        <li>IBM: Data Analysis with Python</li>
        <li>Cisco Networking Academy: Networks &amp; Cybersecurity</li>
      </ul>
    </td>
  </tr>
</table>

<br />

---

<div align="center">
  <b>Abierto a prácticas preprofesionales y oportunidades remotas (Perú / LATAM · UTC-5)</b><br />
  <sub>Product Engineering · Desarrollo Web Full-Stack · Integración de IA Aplicada</sub>
  <br /><br />
  <a href="https://linkedin.com/in/jose-villanueva-colonia" target="_blank">
    <img src="https://img.shields.io/badge/Hablemos%20en%20LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="Conectar en LinkedIn" />
  </a>
  <a href="mailto:villanuevacoloniaj@gmail.com">
    <img src="https://img.shields.io/badge/Enviar%20Correo-0F172A?style=for-the-badge&logo=gmail&logoColor=F87171" alt="Enviar Correo" />
  </a>
</div>

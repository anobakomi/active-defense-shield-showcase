🛡️ Active Defense Shield — Plateforme SaaS SOAR / IPS Temps Réel

Active Defense Shield est une plateforme SaaS multi-clients de cyberdéfense autonome conçue avec Laravel 13, Redis, Filament v4 et React. Elle détecte les comportements malveillants à la milliseconde et déclenche une neutralisation multi-couches sans intervention humaine.

🎯 Problématique & Solution

Les applications web et boutiques e-commerce subissent continuellement des attaques automatisées : tentatives d'injection SQL, XSS, force brute sur l'authentification, card testing sur les tunnels de paiement et scans de fichiers sensibles.
Active Defense Shield agit comme un bouclier intelligent :
1. Détection & Scoring Haute Vitesse (Redis) : Chaque anomalie alimente un Threat Score dynamique en mémoire sans ralentir les utilisateurs légitimes.
2. Neutralisation Automatique : Dès qu'un seuil critique est atteint (ou qu'un piège Honeypot est déclenché), l'attaquant est banni progressivement au niveau de l'application, du pare-feu serveur (Windows/Linux) et de Cloudflare WAF.
3. Supervision SOC en Direct : Un tableau de bord multi-clients sous Filament v4 et React (propulsé par Laravel Reverb) affiche les menaces neutralisées et leur géolocalisation en temps réel.

📸 Aperçu de l'Interface


1. SOC Live Radar (Temps Réel React + Laravel Reverb)


2. Tableau de Bord Analytique & Tendances 24h (Filament v4)


3. Moteur de Règles Dynamiques & Threat Scoring


🏗️ Architecture Technique

Afficher le code
Télécharger le diagramme au format SVG

🧩 Extrait de Code : Middleware Client (ShieldClientGuard)

Voici le connecteur léger installé sur les applications clientes (ex. E-commerce Laravel) pour communiquer avec l'API centrale d'ingestion :

php
// Exemple d'envoi asynchrone d'une alerte vers le SaaS central
$response = Http::timeout(1.5)
    ->withHeaders(['X-Shield-Key' => config('services.active_shield.key')])
    ->post(config('services.active_shield.url'), [
        'ip' => $request->ip(),
        'event_type' => 'sqli_xss',
        'url' => substr($request->path(), 0, 255),
    ]);


if ($response->successful() && $response->json('action') === 'block') {
    Cache::put("shield:banned:{$request->ip()}", true, now()->addMinutes($response->json('ban_minutes', 15)));
}


Utilisez le code avec précaution.

🛠️ Stack Technologique

• Backend & API : PHP 8.3, Laravel 13, Laravel Sanctum, Laravel Reverb (WebSockets)
• Performance & Cache : Redis (Threat Scoring, Rate Limiting, Verrous distribués)
• Back-Office Multi-Tenant : Filament v4 (Isolation des clients, Widgets temps réel)
• Frontend : React 19, TypeScript, Tailwind CSS, Laravel Echo
• Sécurité & Renseignement : Cloudflare WAF API, AbuseIPDB API, GeoIP, Pare-feu OS (netsh / ufw)


👤 Auteur

Développé par Komi ANOBA — Développeur Full-Stack Laravel & React.

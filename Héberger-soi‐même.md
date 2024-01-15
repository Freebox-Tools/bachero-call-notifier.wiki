Si vous ne souhaitez pas utiliser l'instance déjà hébergée, vous pouvez héberger le service sur votre propre infrastructure.  
Ces étapes permettent l'hébergement d'une instance de Bachero et du module Call Notifier, vous devrez aussi suivre les étapes pour héberger l'[API](https://github.com/Freebox-Tools/api-notifier).

## Prérequis

- [Node.js](https://nodejs.org/fr/) (version 18 ou supérieure)
- Un compte [Discord](https://discord.com/)
- Un compte [Supabase](https://supabase.com/dashboard/sign-in) (gratuit)

## Configurer la base de données

> Cette base de donnée est commune pour le bot Telegram, le bot Discord et l'API. Si vous avez déjà créer un projet Supabase, vous pouvez passer cette étape.

1. Rendez-vous le site de [Supabase](https://supabase.com/dashboard/sign-in) pour créer un compte.
2. Créer un projet et rendez-vous dans les paramètres de celui-ci, puis dans l'onglet "API".
3. Vous pourrez noter les informations suivantes : URL du projet, clé "anon public".
4. Rendez-vous ensuite dans "Table editor" et créer les 3 tables suivantes :

`uniquecode` | `users` | `users` | `status`
:----:|:----:|:----:|:----:
![image](https://github.com/Freebox-Tools/bachero-call-notifier/assets/41506568/2ab2c939-d221-499c-a040-c367aa29bb52) | ![image_2](https://github.com/Freebox-Tools/bachero-call-notifier/assets/41506568/4f141191-58f7-4792-95c7-c430756c597d) | ![image_3](https://github.com/Freebox-Tools/telegram-call-notifier/assets/41506568/2599aba8-783e-4374-9643-93f65ce5a74c) | ![image_4](https://github.com/Freebox-Tools/telegram-call-notifier/assets/41506568/9f0687c9-9bc0-4dd0-8725-bde01f408723)

5. Une fois ces tables ajoutées et configurées avec les bonnes valeurs et les bons types, rendez-vous dans "Authentification" puis dans l'onglet "Policies".
6. Ajoutez cette règle pour chaque table de votre base de données :
![image](https://github.com/Freebox-Tools/bachero-call-notifier/assets/41506568/9e6efcbe-f204-4eb0-8149-2db619be39c1)


## Création d'une instance Bachero

Vous pouvez suivre les instructions sur la [documentation de Bachero](https://bachero.johanstick.fr/docs/intro#h%C3%A9berger-soi-m%C3%AAme)

## Installation du module

1. Rendez-vous dans le dossier de votre instance dans un terminal

2. Installer les dépendances
```sh
npm install freebox-wrapper@latest @supabase/supabase-js@2.21.0
# ou  : pnpm install freebox-wrapper@latest @supabase/supabase-js@2.21.0
```

3. Modifier le fichier `.env` à la racine de votre instance, et ajouter y les variables suivantes :
```sh
CALLNOTIFIER_SUPABASE_LINK=https://****.supabase.co
CALLNOTIFIER_SUPABASE_KEY=<longue clé d'accès à l'API, privée, permet un accès complet à la base de données, voir la partie sur Supabase>
```

4. Télécharger le module de Call Notifier pour Bachero
```sh
cd modules
git clone https://github.com/Freebox-Tools/bachero-call-notifier.git
```

5. Vous devrez ensuite redémarrer votre instance de Bachero
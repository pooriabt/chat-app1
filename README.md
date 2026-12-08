# React Native Chat App Prototype

A cross-platform mobile application prototype built with Expo and React Native. The codebase explores authentication, user navigation, chat-related screens, and voice/video meeting integration.

## Implemented Areas

- Email/password sign-in and sign-up using Supabase Auth
- Expo Router navigation with separate authentication, home, and call route groups
- User-list and chat-related screens
- Voice/video meeting screen using Jitsi Meet embedded in a React Native WebView
- Reusable UI components and Supabase client setup

The repository includes Stream Chat Expo dependencies, but the presence of a dependency alone should not be taken as proof that every chat feature is fully configured or production-ready.

## Technology Stack

- **React Native 0.76**
- **Expo SDK 52**
- **TypeScript**
- **Expo Router**
- **Supabase Auth**
- **Stream Chat Expo** (dependency included)
- **Jitsi Meet** via React Native WebView

## Getting Started

### Requirements

- Node.js (LTS recommended)
- npm
- Expo Go or an Android/iOS development environment

### 1. Install dependencies

```bash
git clone https://github.com/pooriabt/chat-app1.git
cd chat-app1
npm install
```

### 2. Configure environment variables

Create a local `.env` file in the project root:

```env
EXPO_PUBLIC_STREAM_API_KEY=your_stream_public_api_key
EXPO_PUBLIC_SUPABASE_URL=your_supabase_project_url
EXPO_PUBLIC_SUPABASE_ANON_KEY=your_supabase_anon_key
```

Use only public client-side keys in `EXPO_PUBLIC_*` variables. Never put service-role keys, private API secrets, or admin credentials in variables exposed to the client. Do not commit your local `.env` file.

### 3. Start Expo

```bash
npx expo start
```

You can also use:

```bash
npm run android
npm run ios
npm run web
```

Some native features and third-party integrations may require a development build and valid provider configuration; they may not work in Expo Go or without the corresponding service setup.

## Project Structure

```
src/
├── app/
│   ├── (auth)/     # Authentication screens
│   ├── (home)/     # Main app and chat-related screens
│   └── (call)/     # Voice/video call screen
├── components/     # Reusable UI components
├── lib/            # Supabase client
└── providers/      # App providers
```

## Project Status

Prototype / development project. Review configuration, authentication policies, and third-party service setup before using it with real users.

## Author

**Pooria Tavakoli** · [GitHub](https://github.com/pooriabt)

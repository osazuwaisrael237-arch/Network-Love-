# Network Love — production starter

Flutter (Android/iOS/Web) + Supabase backend starter.

## Registration decisions
- Sign-in identifier: email + password.
- Verification: email confirmation AND phone OTP verification before dating actions.
- Members must be 18+.
- Core dating features are free. Optional advertising is not implemented in this starter.

## Requirements
- Flutter stable (3.24+ recommended)
- Supabase project
- Supabase CLI
- Android Studio / Xcode for native builds

## Setup
1. Create a Supabase project.
2. In Supabase Auth settings:
   - Enable Email provider and require email confirmation.
   - Enable Phone provider and configure an SMS provider.
   - Set Site URL and allowed redirect URLs for your web deployment.
3. Run the migration:
   `supabase db push`
   or paste `supabase/migrations/0001_network_love.sql` into the SQL editor.
4. Copy `.env.example` to `.env` and add your Supabase project URL and anon key.
5. Install Flutter packages: `flutter pub get`.
6. Run: `flutter run --dart-define=SUPABASE_URL=... --dart-define=SUPABASE_ANON_KEY=...`
7. Deploy web with your chosen host and configure the redirect URLs.

## Important security setup
- Never put the Supabase `service_role` key in the Flutter app.
- Configure email confirmation and SMS OTP in Supabase Auth.
- Configure SMTP for reliable production email delivery.
- Configure an SMS provider and test delivery/costs before launch.
- Add a privacy policy, terms, community rules, consent flow and account deletion UX.
- Configure storage bucket policies and moderation before enabling public photo uploads.
- Test RLS with separate user accounts before launch.

## Phone verification flow
1. User creates account with email/password.
2. User confirms the email link.
3. Signed-in user enters phone number in E.164 format, e.g. +2348012345678.
4. App sends SMS OTP and verifies it.
5. `profiles.phone_verified_at` is set only after Supabase confirms phone verification.
6. Matching and messaging policies require both email and phone verification.

Supabase's phone OTP verification is distinct from email/password login. Email remains the login identifier.

## Current scope
This is a deployable foundation, not a fully audited dating service. It includes auth, profiles, verification state, likes, mutual matches, conversations, messages and RLS. It does not include video calls, AI moderation, push notifications, advertising SDKs, or a completed admin moderation dashboard.

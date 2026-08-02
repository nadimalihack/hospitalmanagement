# MediFlow Hospital Management System

Production-oriented full-stack Hospital Management System built as a monorepo with two separate Next.js App Router applications and shared Firebase, UI, and domain packages.

## Apps

- `apps/web`: public hospital website and patient portal.
- `apps/admin`: hospital admin and staff panel intended for a separate admin domain.

## Stack

Next.js 16, React 19, TypeScript strict mode, Firebase Auth, Firestore, Storage, Admin SDK, Cloud Functions, Tailwind CSS 4, shadcn-style shared components, React Hook Form, Zod, TanStack Query/Table, Recharts, Lucide icons, PDF/CSV/Excel export utilities.

## Getting Started

1. Copy each example env file:

   ```bash
   cp apps/web/.env.example apps/web/.env.local
   cp apps/admin/.env.example apps/admin/.env.local
   cp firebase/functions/.env.example firebase/functions/.env
   ```

2. Fill in Firebase client values and server credentials.
3. Install dependencies:

   ```bash
   npm install
   ```

4. Seed Firestore:

   ```bash
   npm run seed
   ```

5. Run both apps:

   ```bash
   npm run dev
   ```

   Patient/public app: `http://localhost:3000`

   Admin app: `http://localhost:3001`

## Firebase

Deploy security rules and indexes:

```bash
npm run firebase:deploy:rules
```

Run local emulators:

```bash
npm run firebase:emulators
```

## Security Model

- Patients can only read/write their own patient-owned records.
- Staff access is checked through Firebase custom claims and Firestore role documents.
- Sensitive writes such as billing totals, role changes, appointment slot reservation, and audit logs are routed through server code or Cloud Functions.
- Firestore and Storage rules deny open development access.
- Admin sessions use Firebase Admin verification and HTTP-only cookies.

This scaffold is designed as a strong production foundation. Before handling real protected health information, complete a legal/security review for the applicable jurisdiction and hospital policies.

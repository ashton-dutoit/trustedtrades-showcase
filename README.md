# TrustedTrades

A free website that connects homeowners with plumbers and electricians in Midstream, Centurion and Midrand, South Africa.

**Live site: [trustedtradesmen.co.za](https://trustedtradesmen.co.za)**

![TrustedTrades home page](images/home.png)

## How a job works

```mermaid
flowchart TD
    A[Homeowner sends the job and photos] --> B[I choose a tradesman]
    B --> C[He sends a price or call-out fee]
    C --> D{Does she accept?}
    D -- Yes --> E[They arrange the work directly]
    D -- No --> C
    E --> F[She can leave one review]
```

The site is free for both sides and never holds anyone's money. I still choose the tradesman for each job by hand.

![The job request form](images/request.png)

## What's inside

- **Prices before the drive.** The tradesman and homeowner each get their own private link. He prices the job from her photos, and only she can accept.
- **Private photos.** Location data is removed on the homeowner's phone, and stored photos open only through links that expire.
- **Spam protection.** The form has a trap for bots, a limit on repeat requests, and a check that each upload really is a photo.
- **Forgiving search.** Misspell a suburb, such as "elderaigne", and it still finds Eldoraigne.
- **Checks by a person.** I look at each tradesman's proof of registration myself before he is marked as joined.

![The home check page](images/home-check.png)

## Built with

| Part | Tool |
|---|---|
| Website | Next.js 14, React 18, TypeScript |
| Design | Tailwind CSS, Radix UI |
| Database and sign-in | Supabase (Postgres with row-level security) |
| Tests | Vitest: 617 tests, all passing on 30 December 2026 |
| Hosting | Vercel |

## Where it stands

The site is live and at an early stage. The focus now is on getting the first homeowners in Midstream to use it.

## About the code

The source code is private, so this page has only pictures and an explanation.

Built by [Ashton](https://github.com/ashton-dutoit). All rights reserved.

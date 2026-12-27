# ChargeFinder: Frontend Architecture

A walkthrough of the frontend in the order a system design interview usually goes: requirements, high-level design, deep dives, trade-offs, then questions.

Sections 1–11 describe what is in the code today. Section 12 lists known gaps, and section 13 the target design. Keep the two apart when presenting: "this is what I built" and "this is what I would change" are different claims.

The same architecture as an editable drawing: [frontend-architecture.excalidraw](frontend-architecture.excalidraw).

**Contents**

1. [The 60-second answer](#1-the-60-second-answer)
2. [Requirements](#2-requirements)
3. [High-level design](#3-high-level-design)
4. [Routing and rendering](#4-routing-and-rendering)
5. [Code layers](#5-code-layers)
6. [Component design](#6-component-design)
7. [State management](#7-state-management)
8. [Deep dive: authentication](#8-deep-dive-authentication)
9. [Deep dive: booking and payment](#9-deep-dive-booking-and-payment)
10. [API layer and contracts](#10-api-layer-and-contracts)
11. [Cross-cutting concerns](#11-cross-cutting-concerns)
12. [Known gaps](#12-known-gaps)
13. [Target architecture](#13-target-architecture)
14. [Interview questions and answers](#14-interview-questions-and-answers)

---

## 1. The 60-second answer

> ChargeFinder is a mobile-first web app for finding and booking EV chargers. It serves two kinds of user from one codebase: **drivers**, who search nearby stations, book a slot and pay, and **charge point operators (CPOs)**, who manage stations, chargers and availability.
>
> It is a Next.js 16 App Router application in JavaScript, deployed on Vercel, with a separate Express API. Server layouts handle the session check and redirects. The interactive screens are client components.
>
> Client code is layered: components call hooks, hooks call services, services call repositories, and one `apiFetch` function makes every browser request to our API. Users log in with a Firebase phone OTP, which the backend exchanges for its own httpOnly JWT cookie. Browser API calls go through a Next.js rewrite, so that cookie is first-party and we need no CORS setup. Payments use Razorpay Checkout, and the backend webhook, not the browser, confirms the booking.

## 2. Requirements

### Functional (built)

| Driver | Operator (CPO) |
|---|---|
| Phone OTP login, role selection, profile setup | Same login, separate profile setup |
| Nearby stations sorted by distance, with text search | List own stations |
| Chargers per station with price, power and status | Create and edit a station |
| Availability slots and cost estimate | Add and edit chargers |
| Book and pay through Razorpay | Define availability slots |
| Booking history, reviews (read only), profile | |

### In the PRD but not built in this UI

Live map, 2W/4W and connector filters, vehicle management screens, fault reporting, and data freshness labels. Source: [ChargeFinder_PRD_V3.md](ChargeFinder_PRD_V3.md).

### Non-functional

| Goal | Why it matters here | Design response |
|---|---|---|
| Mobile first | Drivers use it on the road | Single `max-w-sm` column, bottom navigation |
| Works without GPS | Users deny location permission | Geolocation resolves to `null`; the list still loads |
| Secure session | Payments and personal data | JWT in an httpOnly cookie, never read by JavaScript |
| Correct payments | Money is involved | The server sets the price; a webhook confirms |
| Clear failures | Mobile networks are unreliable | Loading, error and empty states on data screens |

## 3. High-level design

```mermaid
flowchart LR
    subgraph Browser
        UI["React client components"]
        QC["React Query cache"]
        ZS["Zustand stores"]
        FB["Firebase Auth SDK"]
        RZ["Razorpay Checkout"]
    end

    subgraph Vercel["Next.js on Vercel"]
        SL["Server layouts: session check, redirects"]
        RW["Rewrite: /api/*"]
    end

    API["Express API"]
    DB[("MongoDB")]
    FBS["Firebase"]
    RZS["Razorpay"]

    UI --- QC
    UI --- ZS
    UI -->|"page request"| SL
    SL -->|"GET /user/me, cookie forwarded"| API
    UI -->|"same-origin /api/v1/*"| RW
    RW --> API
    API --> DB
    FB -->|"send and confirm OTP"| FBS
    API -->|"verify ID token"| FBS
    RZ -->|"payment"| RZS
    API -->|"create order"| RZS
    RZS -->|"webhook"| API
```

There are two paths to the API:

| Caller | URL | Cookie handling |
|---|---|---|
| Browser | `/api/v1/*`, rewritten in [next.config.js](../next.config.js) | Sent automatically (same origin) |
| Server layout | `NEXT_PUBLIC_API_URL` directly | Forwarded by hand in the `Cookie` header |

**Why the rewrite?** Without it, the frontend and API are on different domains. The session cookie becomes third-party, which some browsers block, and every call needs CORS. The cost is an extra network hop.

### Technology choices

| Choice | Reason | Alternative considered |
|---|---|---|
| Next.js App Router | Server-side redirects before the page shows, nested layouts, Vercel deployment | Vite SPA: simpler, but auth redirects happen after load |
| React Query | Caching, deduplication, request status | `useEffect`: still used in several places, see section 12 |
| Zustand | Small shared client state, no provider needed | Redux: too much for two small stores |
| Tailwind v4 + CSS variables | Theme tokens change once and apply everywhere | CSS modules |
| Firebase phone auth | OTP delivery and abuse protection handled for us | Own SMS provider |

## 4. Routing and rendering

```text
src/app/
├── layout.jsx                      Server  html, fonts, metadata, QueryProvider
├── page.jsx                        Server  "/" redirects by role
├── (public)/
│   ├── layout.jsx                  Server  sends logged-in users away
│   └── login/page.jsx              Client
└── (protected)/
    ├── layout.jsx                  Server  requires cookie; AuthProvider + app shell
    ├── select-role/                Client  onboarding step 1
    ├── signup/                     Client  driver onboarding
    ├── operator-signup/            Client  operator onboarding
    ├── dashboard/                  Client  nearby stations
    ├── stations/[stationId]/       Client  chargers, slots, booking
    ├── bookings/                   Client
    ├── profile/                    Client
    └── cpo/
        ├── layout.jsx              Client  operator tabs
        ├── page.jsx                Client  my stations
        └── stations/new/ and stations/[stationId]/
```

**Route groups.** `(public)` and `(protected)` do not appear in the URL. They let each area have its own layout, so the session rule is written once per area.

**Rendering.** Every application route is rendered per request (`ƒ` in the build output) because the layouts read cookies. Only `/_not-found` is static.

**Server/client boundary.** Layouts are server components; all pages except `/` are client components. This suits screens that depend on GPS, forms and payment. The cost is a request waterfall:

```mermaid
sequenceDiagram
    participant B as Browser
    participant N as Next.js
    participant A as API
    B->>N: GET /dashboard
    N->>A: GET /user/me
    A-->>N: profile
    N-->>B: HTML shell with skeleton
    Note over B: download JS, hydrate
    par
        B->>A: GET /user/me (again, for AuthProvider)
    and
        Note over B: wait for GPS, up to 8 s once requested
        B->>A: GET /stations/nearby
    end
    A-->>B: stations
```

## 5. Code layers

```mermaid
flowchart TD
    P["Pages: src/app"] --> C["Components: src/components"]
    P --> H["Hooks: src/hooks"]
    C --> H
    P --> S
    C --> S
    H --> S["Services: src/services"]
    S --> R["Repositories: src/repositories"]
    R --> F["apiFetch: src/lib/api/client.js"]
    F --> X["/api/v1/*"]
```

| Layer | Responsibility | Must not |
|---|---|---|
| Page | Compose the screen, choose which state to show | Build URLs |
| Component | Render UI, handle interaction | Call `fetch` |
| Hook | Own loading, error and data state | Know HTTP details |
| Service | Named use cases, such as `createBooking` | Know about React |
| Repository | Endpoints, query strings, default values | Hold business rules |
| `apiFetch` | Base path, cookies, JSON, `ApiError` | Know any endpoint |

**Example: loading a station's chargers**

```text
StationChargersPage
  → useChargers(stationId)                       status, error, retry
    → ChargerService.fetchStationChargers()
      → ChargerRepository.findChargersByStationId()
        → apiFetch("/stations/:id/chargers")
```

**Trade-off to raise yourself:** most services only forward to a repository. The layer earns its place when a use case combines calls or applies rules. At this size, merging services and repositories would be reasonable.

## 6. Component design

```mermaid
flowchart TD
    RL["RootLayout"] --> TI["ThemeInitializer"]
    RL --> QP["QueryProvider"]
    QP --> PL["ProtectedLayout"]
    PL --> AP["AuthProvider"]
    AP --> CH["App shell: header + BottomNav"]
    CH --> D["Dashboard"]
    CH --> SD["Station detail"]
    CH --> CPO["CPO pages"]
    D --> SS["StationSearch"]
    D --> SC["StationCard"]
    SD --> CC["ChargerCard"]
    CC --> CAS["ChargerAvailabilitySlots"]
    CC --> CR["ChargerReviews"]
    CPO --> FF["FormField"]
```

Patterns used:

- **Logic in a hook, UI in components.** [usePhoneAuth](../src/hooks/usePhoneAuth.js) owns the whole OTP flow. `PhoneNumberForm` and `OtpVerificationForm` only receive props, so they can be tested without Firebase.
- **Fetch on demand.** Slots and reviews mount, and therefore load, only when the user expands a charger.
- **Shared primitives.** `FormField` handles label and input; `CardSkeleton` handles loading.
- **One shell, two modes.** The shell hides the bottom navigation under `/cpo`.

## 7. State management

The rule is to **choose the tool by who owns the data**.

| Kind of state | Tool | Examples |
|---|---|---|
| Server data | React Query | Profile, operator's station list |
| Server data, not yet migrated | `useEffect` + `useState` | Nearby stations, chargers, bookings, slots |
| Session access | Context over React Query | `useAuth()` |
| Shared client state | Zustand | Theme, selected station |
| Local UI state | `useState` | Forms, open panels, chosen slot |
| Persistent preference | `localStorage` | Theme, last phone number |
| URL state | Route params | `stationId` |

Three details worth explaining:

**Auth context has no copy of the user.** `AuthProvider` reads the `["authProfile"]` query and writes to it with `setQueryData`. The cache is the single source of truth, so the two cannot drift apart.

**The selected station is only a hint.** The chargers endpoint returns no station name, so `StationCard` stores the clicked station in Zustand for the next page. The detail page uses it only if its ID matches the URL. After a refresh, the header falls back to "Chargers".

**Cancelled effects.** Hand-written fetches set `cancelled = true` on cleanup, so a slow old response cannot overwrite a newer one. The request itself still runs; `AbortController` would stop it.

## 8. Deep dive: authentication

```mermaid
sequenceDiagram
    actor U as User
    participant B as Browser
    participant F as Firebase
    participant A as Express API

    U->>B: Enter phone number
    B->>F: signInWithPhoneNumber + invisible reCAPTCHA
    F-->>U: SMS with OTP
    U->>B: Enter 6 digits (auto-submits)
    B->>F: confirm(otp)
    F-->>B: Firebase ID token
    B->>A: POST /auth/otp/verify
    A->>F: verify ID token
    A->>A: find or create user
    A-->>B: Set-Cookie: token (httpOnly, 7 days) + user
    B->>B: getPostAuthRoute(user)
```

**Why exchange the Firebase token?** Firebase proves the user owns the phone number. Our own session carries our roles, has our chosen lifetime, and sits in a cookie that JavaScript cannot read. The rest of the system does not depend on Firebase.

### Where the user goes after login

| Condition | Destination |
|---|---|
| No role | `/select-role` |
| Role but no name, driver | `/signup` |
| Role but no name, operator | `/operator-signup` |
| Complete, operator | `/cpo` |
| Complete, driver | `/dashboard` |

This lives in [utils/auth.js](../src/utils/auth.js) as a pure function, which makes it easy to unit test.

### Where access is enforced

| Layer | Check | Purpose |
|---|---|---|
| `(protected)/layout.jsx` | Cookie exists | User experience |
| Express `requireAuth` | JWT is valid | **Security** |
| Express `requireRole` | Operator role on `/operator/*` | **Security** |

A driver who types `/cpo` sees the operator shell, but the API refuses the data. The UI guard is for convenience; the API is the security boundary.

## 9. Deep dive: booking and payment

```mermaid
sequenceDiagram
    actor U as Driver
    participant B as Browser
    participant A as Express API
    participant R as Razorpay

    U->>B: Choose slot
    B->>A: GET /chargers/:id/estimate?slotId
    A-->>B: estimated cost
    U->>B: Book & Pay
    B->>A: POST /bookings {chargerId, slotId}
    A->>A: check slot, calculate price
    A->>R: create order
    A-->>B: keyId, razorpayOrderId, amount
    B->>R: open Checkout
    U->>R: pay
    R-->>B: handler() called
    B-->>U: "Payment received, confirmed shortly"
    R->>A: signed webhook
    A->>A: verify signature, update order, mark slot BOOKED
```

UI states:

```mermaid
stateDiagram-v2
    [*] --> idle
    idle --> processing: Book & Pay
    processing --> success: handler
    processing --> error: request or payment fails
    processing --> idle: modal closed
    error --> processing: try again
    error --> idle: modal closed
    success --> idle: choose another slot
```

**Decisions:**

- **The browser never sends a price.** It sends IDs, and the server calculates the amount. Otherwise a user could edit the request.
- **The browser callback is not proof of payment.** It can be faked, or lost if the tab closes. The message therefore says "will be confirmed shortly".
- **The Razorpay script loads late.** `next/script` with `lazyOnload`, only when slots are open.

**Limitation:** the slot is marked booked only when payment is captured. Two drivers can both open Checkout for the same slot and both pay. The fix belongs on the server: hold the slot with an expiry when the order is created, and refund if the hold is lost. The UI would then show a countdown.

## 10. API layer and contracts

`apiFetch` in [client.js](../src/lib/api/client.js) adds the base path, sends cookies, parses JSON, and turns non-2xx responses into `ApiError` with `status` and `code`. That lets callers treat cases differently; `userRepository`, for example, turns a 404 into `null`.

| Feature | Endpoint |
|---|---|
| Login, logout | `POST /auth/otp/verify`, `POST /auth/logout` |
| Profile | `GET /user/me`, `PATCH /user/me`, `PATCH /user/role` |
| Discovery | `GET /stations/nearby?lat&lng&radiusKm` |
| Chargers | `GET /stations/:id/chargers` |
| Slots, estimate, reviews | `GET /chargers/:id/availability-slots`, `/estimate`, `/reviews` |
| Bookings | `POST /bookings`, `GET /bookings/my` |
| Operator | `GET`, `POST /operator/stations`; `GET`, `PATCH /operator/stations/:id`; `POST .../chargers`; `PATCH .../chargers/:id` |

Most responses use `{ success, data }` and errors `{ error: { code, message } }`. The login endpoint differs: it returns `user` at the top level, and its `error` is a plain string.

## 11. Cross-cutting concerns

**Theming.** Colours are Material-style tokens (`surface`, `on-surface`, `primary`) defined as CSS variables in [globals.css](../src/app/globals.css). Dark mode adds a `.dark` class to `<html>` and the variables change, so components need no `dark:` variants. The user can choose light, dark or system.

**Errors.** Data screens handle loading, error and empty states, and the main lists offer Retry. There are no `error.jsx` boundaries, so an unexpected render error falls to the framework's default screen.

**Performance.** Fonts are self-hosted by `next/font`, slots and reviews load on demand, and search filters in memory with `useMemo`. The chunk containing Firebase Auth is about 33 KB gzipped and loads on protected pages too, because `LogoutButton` imports Firebase.

**Accessibility.** Inputs have labels, skeletons are hidden from screen readers, and star ratings have text labels. Gaps: white text on the light-theme primary green (`#22c55e`) has a contrast of about 2.3:1, below the 4.5:1 WCAG AA minimum, and the theme radio group lacks arrow-key support.

**Configuration.** `NEXT_PUBLIC_API_URL` and `NEXT_PUBLIC_APP_URL`. The Firebase web config is hard-coded. Its API key is a public identifier, not a secret, but hard-coding prevents separate staging and production projects.

**Quality.** The production build passes. There are no automated tests.

## 12. Known gaps

Found by reading the code and the backend it calls. The bugs have not been reproduced in a running app.

### Fix first

| # | Problem | Effect | Fix |
|---|---|---|---|
| 1 | [client.js:13](../src/lib/api/client.js#L13) logs all request options | Firebase ID tokens and signup passwords appear in the browser console | Remove it, and the user log in `utils/auth.js` |
| 2 | [select-role](../src/app/(protected)/select-role/page.jsx) always goes to `/dashboard` | New operators land on the driver screen, and new drivers skip `/signup` | Use `getPostAuthRoute(updatedUser)` |
| 3 | Logout sets the cached profile to `null`, which stays fresh for 5 minutes | Logging in again in the same tab can show an empty profile; other cached data, such as operator stations, also survives | Call `queryClient.clear()` on logout |
| 4 | The protected layout renders even if `/user/me` fails | An expired session shows error cards instead of the login page | Redirect on 401; show an error on 5xx |
| 5 | Operators save hours as `"06:00-23:00"`; the nearby API reads `.open` and `.close` | Drivers never see hours for stations created in the portal | Agree on one shape in the API |

### Then

| # | Problem | Fix |
|---|---|---|
| 6 | OTP login waits a fixed 4 seconds after success | Remove the `setTimeout` |
| 7 | Session check is in layouts, which do not re-run on client navigation | Check in a shared server function; handle 401 in the client |
| 8 | `redirectionPath` prefers driver; `getPostAuthRoute` prefers operator | Keep one function |
| 9 | "Book & Pay" does nothing if the Razorpay script has not loaded | Disable the button until ready; show a message on failure |
| 10 | Theme is applied after hydration, so dark-mode users may see a light flash | Small inline script in `<head>` |
| 11 | `/bookings/my` is paginated, but the UI loads only the first page | Load more, or infinite query |
| 12 | Two ESLint configs. `eslint.config.js` wins, so the Next.js rules never run, and `npm run lint` also scans `.next` | Keep `eslint.config.mjs`; with it, `src` has 0 errors and 2 warnings |
| 13 | `proxy.js` is empty but still runs on every request | Use it for the cookie check, or delete it |
| 14 | The operator station page is 574 lines and uses `alert()` for errors | Split out the forms; show inline errors |
| 15 | Unused code: `lib/services/userService.js` (broken import), `useAppUserStore`, `usePostAuthRoute`, `DateTimePicker`, `ServiceWorkerRegistration` (no `sw.js`) | Delete, or finish the feature |

## 13. Target architecture

```mermaid
flowchart LR
    PX["proxy.js: cookie check"] --> SP["Server page"]
    SP --> VS["verifySession, wrapped in React cache()"]
    VS --> API["Express API"]
    SP -->|"prefetched data"| HB["HydrationBoundary"]
    HB --> CC["Client components"]
    CC --> RQ["React Query: queries and mutations"]
    RQ --> AF["apiFetch with 401 handling"]
    AF --> API
```

1. **Session in three places, each with one job.** Proxy does a quick cookie check, `verifySession()` checks on the server close to the data, and the API authorises. This follows the authentication guide shipped with this Next.js version.
2. **React Query for all server data.** Query keys such as `["chargers", stationId]`, with mutations that invalidate them. This removes the repeated `cancelled` and `reloadKey` code.
3. **Server prefetch where possible.** Bookings, profile and operator stations do not need GPS, so they can arrive with the HTML. Nearby stations stay on the client.
4. **Feature folders as the app grows:** `features/booking`, `features/stations`, `features/cpo`, plus a shared `components/ui`.
5. **Tests in order of risk.** Unit tests for routing and formatting, component tests with a mocked API for booking states, and Playwright for login → book → pay in Razorpay test mode.
6. **Monitoring.** Error tracking and Core Web Vitals, plus a funnel from search to paid booking.

### If traffic grows 100 times

| Pressure | Response |
|---|---|
| Large station lists | Search by map area on the server, paginate, virtualise the list |
| Search on every keystroke | Debounce and move filtering to the API |
| Stale availability | Short polling first; server-sent events if polling is not enough |
| Repeated `/nearby` calls | Round coordinates to a grid and cache briefly |
| Two products in one app | The route split already separates JavaScript; split deployments only if teams need it |

## 14. Interview questions and answers

**Why Next.js if almost every page is a client component?**
The server layouts redirect before the user sees a protected page, and routing, fonts and deployment come built in. But I am not using its full value yet. Bookings and profile could be fetched on the server, and that is my next step.

**Why both React Query and Zustand?**
They solve different problems. Server data can become stale and needs caching and refetching. Theme is owned by the client and does not. Putting server data in Zustand would mean writing a cache by hand.

**Why not keep the JWT in localStorage?**
Any injected script could read it. An httpOnly cookie cannot be read by JavaScript. The trade-off is CSRF: browsers attach cookies automatically. The API currently sets `SameSite=None` in production. Because browser calls go through the rewrite, I would test moving to `Lax`.

**Can a driver open the operator portal?**
They can load the shell, but every operator endpoint requires the operator role, so no data is returned. I would add a role check in the server layout for a better experience.

**What if the user closes the tab right after paying?**
Razorpay calls our webhook from its server, so the booking is still confirmed and appears in booking history. The browser callback only updates the message.

**How do you handle denied location permission?**
The geolocation hook never rejects. Denied, timed out and unsupported all return `null`, and the list loads without distances. It also waits for that result, so we fetch once rather than twice.

**How do you prevent race conditions?**
In effects, a `cancelled` flag ignores old responses. React Query handles this through query keys. The double-booking race cannot be solved in the UI; it needs a hold on the server.

**How would you make the first load faster?**
Measure first. The likely wins are sending the profile from the server layout instead of fetching it twice, loading Firebase only on login and logout, and showing stations before GPS resolves.

**How would you add the live map?**
A separate client component loaded with `next/dynamic`, because map libraries are large. The map area goes in the URL so views can be shared, and movement is debounced. The list stays as the accessible alternative.

**Why JavaScript rather than TypeScript?**
It was a project decision for speed. The cost is real: the opening-hours mismatch in section 12 is the kind of error shared types would catch. Runtime validation in the repositories would give much of that protection without a migration.

**What are you least happy with?**
Two data-fetching styles side by side. I introduced React Query for some screens and left others on effects, so caching differs between them. I would migrate one hook at a time, since their return values can stay the same.

**What did you do well?**
Clear boundaries. No component builds a URL, one function makes every browser request to our API, and payment truth stays on the server. That means most of the fixes above are changes in one place.

### More questions by topic

Short answers to practise from. Expect a "why?" after each one.

#### Rendering

| Question | Answer |
|---|---|
| SSR, SSG or CSR? | A mix. Layouts render per request because they read cookies; screen data is fetched in the browser. Nothing useful can be static, since every screen is personal. |
| What happens when I open `/dashboard`? | The server checks the cookie and calls `/user/me`, then sends a shell with a skeleton. The browser hydrates, asks for location, and fetches stations. |
| What is hydration, and what breaks it? | React attaches to the server's HTML. It breaks when the first client render differs. That is why the saved phone number is read from `localStorage` in an effect, not during render. |
| Why don't layouts re-run on navigation? | Next.js keeps shared layouts mounted and fetches only the changed segment. It is fast, but a layout is a weak place for a session check. |

#### State and data

| Question | Answer |
|---|---|
| `staleTime` or `gcTime`? | `staleTime` is how long data counts as fresh, so no refetch. `gcTime` is how long unused data stays in memory. The profile uses 5 and 10 minutes. |
| Does Context cause extra renders? | Yes, every consumer re-renders when its value changes. Here it changes rarely, so the cost is small. Zustand selectors avoid it for theme. |
| What happens on a hard refresh? | Memory state is lost. The profile is refetched, the theme comes back from `localStorage`, and the station page falls back to a generic title. |
| How do updates appear after an edit? | The operator page merges the API response into local state. With React Query, I would invalidate the station query instead. |

#### Authentication and security

| Question | Answer |
|---|---|
| How do you prevent XSS? | React escapes text by default, and we never use `dangerouslySetInnerHTML`. There is no Content Security Policy yet; I would add one. |
| What if the session expires mid-use? | The API returns 401 and the screen shows an error. It should redirect to login, with one 401 handler in the client. |
| Is the Firebase API key a leak? | No, it only identifies the project. Protection comes from authorised domains, reCAPTCHA and server-side token verification. |
| What happens on logout? | The API clears the cookie, Firebase signs out, and the cached profile is reset. Clearing the whole cache is a known gap. |

#### Booking and payment

| Question | Answer |
|---|---|
| Can a user change the price? | No. The browser sends only charger and slot IDs, and the server calculates the amount. |
| How do you stop a double click? | The button is disabled while a payment is in progress. That does not cover two tabs or a retry, so the API also needs an idempotency key. |
| What if payment succeeds but the webhook is late? | The booking shows "Pending payment" until it arrives. I would poll the booking status briefly after checkout. |

#### Performance

| Question | Answer |
|---|---|
| How do you measure it? | Lighthouse in development, then Core Web Vitals from real users. Real-user monitoring is not set up yet. |
| What if there are 10,000 stations? | Filter and paginate on the server and virtualise the list. The current in-memory search suits only small lists. |
| When does `useMemo` help? | When it skips costly work or keeps a reference stable. For a short station list the saving is small. |

#### Quality

| Question | Answer |
|---|---|
| What would you test first? | `getPostAuthRoute`, because it is pure and a mistake sends users to the wrong place. Then the booking states, then one end-to-end payment. |
| How do you debug a production issue? | Reproduce it, check the network call, then trace down the layers: component, hook, service, repository, API. Error tracking would shorten this. |

#### Behavioural: prepare your own answers

Only you can answer these truthfully. Use situation, action, result, and what you learned.

| Question | Possible starting point from this project |
|---|---|
| What was the hardest bug? | Session cookies between two domains, solved with the rewrite, if you worked on it |
| Which decision do you regret? | Two data-fetching styles |
| What did you build yourself? | Be exact about your part, the team's part, and any AI help |
| What did you learn? | The browser cannot be trusted with payment or access decisions |

#### Questions you can ask them

- How do you split server and client components in your codebase?
- Who owns the API contract between frontend and backend?
- How do you find out that a release has made things worse for users?

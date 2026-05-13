# 📘 NIT Jamshedpur Freshers Guide — Product Requirements Document

**Version:** 1.1  
**Author:** NIT JSR Dev Team  
**Last Updated:** May 2026  
**Target Audience:** NIT Jamshedpur Freshers (Batch 2026 onwards)

---

## 1. Project Overview

The **NIT JSR Freshers Guide** is a comprehensive, student-built web application serving as a one-stop digital companion for incoming freshers at the National Institute of Technology, Jamshedpur. It consolidates academic tools, campus navigation, community features, and utility services into a single accessible platform — reducing the overwhelming onboarding experience for new students.

### 1.1 Goals
- Help freshers navigate campus life from Day 1
- Aggregate academic, social, and administrative information in one place
- Foster a connected and helpful student community
- Provide tools that seniors use manually today (GPA calculators, leaderboards, PYQ hunting)

### 1.2 Target Users
| User Type | Description |
|---|---|
| **Primary** | NIT JSR Freshers (1st year UG students) |
| **Secondary** | All UG students (2nd–4th year), for leaderboards, marketplace, mentorship |
| **Tertiary** | Alumni (for placement data contributions) |

### 1.3 Platform
- Web Application (responsive — mobile-first)
- Installable as a PWA (Progressive Web App) for offline access
- Supports dark mode

---

## 2. Tech Stack

| Layer | Technology |
|---|---|
| **Framework** | Next.js 14+ (App Router) — handles both frontend and backend via API Routes |
| **Language** | TypeScript |
| **Styling** | Tailwind CSS + shadcn/ui |
| **Database** | MongoDB (via Mongoose ODM) |
| **Auth** | NextAuth.js v5 with Google OAuth Provider |
| **Maps** | Leaflet.js + react-leaflet |
| **File Storage** | Cloudinary (notes, PYQs, images, club photos) |
| **Email** | Resend (transactional emails + notifications) |
| **Hosting** | Vercel (full-stack deployment — frontend + API routes together) |
| **Domain** | Custom domain purchased via Namecheap / GoDaddy / Hostinger — pointed to Vercel |
| **PWA** | next-pwa library (service workers + web app manifest) |

### 2.1 Architecture Notes
- Next.js API Routes (`/app/api/...`) replace the need for a separate Express.js backend
- MongoDB Atlas (free tier for dev, M10+ for production) as the managed cloud database
- All server-side logic runs as Vercel Serverless Functions — no separate backend server to maintain
- Environment variables managed via Vercel's built-in environment variable system
- No separate backend deployment needed — one `vercel deploy` ships everything

### 2.2 Project Structure
```
nitjsr-guide/
├── app/
│   ├── (auth)/          # Login, onboarding pages
│   ├── (dashboard)/     # Main app pages (map, attendance, etc.)
│   ├── admin/           # Admin panel pages
│   └── api/             # All backend API routes (Next.js API Routes)
│       ├── auth/        # NextAuth handlers
│       ├── attendance/
│       ├── notes/
│       ├── leaderboard/
│       └── ...          # One folder per feature
├── components/          # Shared UI components
├── lib/
│   ├── mongodb.ts       # MongoDB connection singleton
│   ├── auth.ts          # NextAuth config
│   └── utils.ts
├── models/              # Mongoose schemas
├── public/              # Static assets
└── middleware.ts        # Route protection middleware
```

### 2.3 Domain Setup
- Purchase domain from **Namecheap** / **GoDaddy** / **Hostinger** (recommended: `nitjsrguide.in` or `freshers.nitjsr.ac.in` if institute provides a subdomain)
- Add domain to Vercel project → Vercel auto-provisions SSL certificate via Let's Encrypt
- DNS: Point nameservers to Vercel's DNS, or add Vercel's A/CNAME records at the registrar
- Custom domain active within 24–48 hours of DNS propagation

---

## 3. Authentication & Authorization

### 3.1 Requirements
- Implemented using **NextAuth.js v5** with the **Google OAuth Provider**
- Login restricted to `@nitjsr.ac.in` email domain — enforced in the NextAuth `signIn` callback by checking `account.email` domain
- Sessions managed by NextAuth using **JWT strategy** (stored in HTTP-only cookies — no manual JWT handling needed)
- Session expiry: 7 days (configurable in NextAuth config)
- On first login, user is redirected to an onboarding page to complete profile: branch, year, roll number, hostel
- User document auto-created in MongoDB on first OAuth sign-in via NextAuth `session` / `jwt` callbacks
- Route protection via Next.js `middleware.ts` — unauthenticated users redirected to `/login`
- Admin routes (`/admin/*`) additionally protected by role check in middleware

### 3.2 Roles & Permissions
| Role | Permissions |
|---|---|
| `fresher` | Read all, rate mess, post lost/found, use marketplace, join mentorship |
| `senior` | All fresher permissions + upload notes/PYQs, opt into mentorship |
| `moderator` | All senior permissions + approve uploads, moderate confession wall |
| `admin` | Full access including user management, analytics, notice publishing |

---

## 4. Feature Specifications

---

### Feature 01 — Campus Navigation Map

**Priority:** P0 (Critical)

**Description:**  
An interactive, zoomable campus map of NIT Jamshedpur with categorized, clickable markers for all key locations.

**Functional Requirements:**
- Render a custom campus map using Leaflet.js or embedded SVG overlay on satellite imagery
- Categorized markers: Academic Blocks, Hostels, Mess, Library, Sports Complex, Medical Centre, Admin Block, Canteen, ATM, Auditorium, Guest House, Security Posts
- Clicking a marker shows: name, photo, description, timings (if applicable), contact (if applicable)
- Search bar to find a location by name
- Filter by category (toggle layers)
- "Get Directions" — show walking path from current location to selected destination using GPS
- Indoor floor maps for major academic blocks (optional — Phase 2)

**Non-Functional Requirements:**
- Map loads within 3 seconds on 4G
- Works offline (cached tile layer via PWA service worker)
- Accessible with keyboard navigation

---

### Feature 02 — Attendance Tracker

**Priority:** P0 (Critical)

**Description:**  
Subject-wise attendance display pulled from the NIT JSR SAP portal, with warnings and projection tools.

**Functional Requirements:**
- Students log in using SAP credentials (stored securely, used only for scraping/API calls)
- Display subject-wise attendance: present / total / percentage
- Color-coded indicators: Green (≥ 75%), Yellow (65–74%), Red (< 65%)
- Warning banner when any subject drops below 75%
- **Attendance Projection Calculator:** Input planned leaves → shows projected attendance at end of semester
- **Classes-to-recover tool:** Shows how many consecutive classes needed to reach 75% from current %
- Last synced timestamp shown; manual refresh option

**Non-Functional Requirements:**
- SAP credentials never stored in plaintext
- Data synced at most every 15 minutes to avoid portal overload
- Graceful error handling if SAP is down

---

### Feature 03 — CGPA Leaderboard

**Priority:** P1 (High)

**Description:**  
Branch-wise and batch-wise CGPA rankings pulled from the SAP portal or manually maintained.

**Functional Requirements:**
- Display rankings filtered by: Branch, Batch/Year, Gender (optional)
- Show: Rank, Name (or anonymous), Roll No, CGPA
- Student's own rank highlighted prominently
- Toggle to view senior batches' historical CGPA distributions
- **Privacy Controls:** Students can opt out of public listing (default: opted in)
- Search by name or roll number
- Department topper badge, Institute topper badge

**Non-Functional Requirements:**
- Leaderboard refreshed after each result declaration
- Opt-out respected immediately and retroactively

---

### Feature 04 — Notes & PYQs Repository

**Priority:** P0 (Critical)

**Description:**  
A searchable, community-curated repository of lecture notes, previous year question papers, and lab manuals.

**Functional Requirements:**
- Browse by: Branch → Semester → Subject → Type (Notes / PYQ / Lab Manual / Reference)
- File formats supported: PDF, DOCX, PPTX, images
- Upload portal for seniors/students (requires moderator approval before going live)
- Each resource shows: uploader name, upload date, file size, download count, community rating (1–5 stars)
- Search across all resources by keyword, subject code, or professor name
- Bookmark/save resources to personal collection
- Report broken or inappropriate files

**Non-Functional Requirements:**
- Max file upload size: 50 MB
- Files stored on Cloudinary — not on Vercel (Vercel has no persistent filesystem)
- Virus/malware scan on upload
- CDN-served for fast downloads

---

### Feature 05 — Clubs & Societies Directory

**Priority:** P1 (High)

**Description:**  
A comprehensive, filterable directory of all NIT JSR clubs with individual profile pages.

**Functional Requirements:**
- Categories: Technical, Cultural, Sports, Literary, Social/NSS, Media
- Each club page includes: description, history, achievements, current core team with photos, social media links, past events gallery, recruitment timeline
- **Recruitment Alert:** Students can subscribe to be notified when a club opens registrations
- Contact form to reach club coordinators
- Admin panel for club coordinators to update their own page

**Non-Functional Requirements:**
- Club pages editable only by verified club coordinators
- Recruitment alerts delivered via email + in-app notification

---

### Feature 06 — Campus Hangout Spots

**Priority:** P2 (Medium)

**Description:**  
A curated, photo-rich guide to the best hangout spots on campus and nearby Jamshedpur.

**Functional Requirements:**
- Cards for each spot: photo gallery, name, description, vibe tags (e.g., #quiet #studyspot #latenight), timings, location pin (linked to campus map)
- Categories: On-Campus, Near Campus, Jamshedpur City
- Student reviews and star ratings
- "Add a Spot" feature — students suggest new spots (moderated before going live)
- Filter by vibe, time of day, distance

**Non-Functional Requirements:**
- Photos optimised and lazy-loaded
- Minimum 3 community reviews before a spot appears publicly

---

### Feature 07 — Placement Statistics

**Priority:** P1 (High)

**Description:**  
Transparent, year-wise placement data to help freshers set long-term career targets.

**Functional Requirements:**
- Filter by: Year, Branch, Company type (Dream/Mass/Higher Studies)
- Stats displayed: Average CTC, Median CTC, Highest CTC, Total offers, % placed per branch
- Company cards: logo, role offered, CTC, branches eligible, year
- **Timeline view:** Placement season progress bar (companies visited vs total expected)
- Data sourced from admin uploads + verified alumni contributions
- Download full report as PDF

**Non-Functional Requirements:**
- Data updated by admin only (no open editing)
- Sensitive data (individual student packages) not disclosed — only aggregated stats

---

### Feature 08 — GPA Calculator

**Priority:** P1 (High)

**Description:**  
An interactive simulator for students to project SGPA/CGPA with hypothetical grades.

**Functional Requirements:**
- Pre-loaded subject and credit lists by branch and semester (NIT JSR grading scheme)
- Student selects expected grade (O, A+, A, B+, B, C, P, F) per subject
- Auto-calculates SGPA instantly
- **CGPA Projection:** Enter previous semester SGPAs + simulate current → shows projected cumulative CGPA
- **"What grade do I need?" tool:** Input target CGPA → calculator tells what grades are needed in remaining subjects
- Save/share calculation as a link

**Non-Functional Requirements:**
- Fully client-side (no API calls needed)
- NIT JSR grade point table hardcoded and verified

---

### Feature 09 — Semester Roadmap

**Priority:** P2 (Medium)

**Description:**  
A visual, interactive subject-prerequisite and semester planning tree per branch.

**Functional Requirements:**
- DAG (Directed Acyclic Graph) visualization of all subjects across 8 semesters
- Nodes show: subject name, code, credits, type (core/elective/lab)
- Edges show prerequisite relationships
- Click a node to see: syllabus overview, typical difficulty rating (community-rated), recommended resources, professor notes
- Highlight elective slots and let students mark choices
- Filter by semester

**Non-Functional Requirements:**
- Graph rendered with D3.js or React Flow
- Mobile-friendly horizontal scroll layout

---

### Feature 10 — Mess Menu & Rating

**Priority:** P1 (High)

**Description:**  
Weekly mess menus per hostel with daily meal ratings and community feedback.

**Functional Requirements:**
- Select hostel → view weekly menu (breakfast, lunch, snacks, dinner) per day
- Menu updated by mess admin or hostel coordinators weekly
- Students rate each meal slot (1–5 stars) + optional text comment — one rating per student per meal
- Aggregated rating displayed alongside each meal
- **Mess comparison:** Side-by-side rating comparison across hostels for the week
- Historical rating graph (last 4 weeks trend)

**Non-Functional Requirements:**
- Ratings close 2 hours after the meal slot ends
- Admin panel for mess coordinators to update menu

---

### Feature 11 — Lost & Found Board

**Priority:** P2 (Medium)

**Description:**  
A community notice board for lost and found items on campus.

**Functional Requirements:**
- Post types: Lost / Found
- Each post: photo (optional), item name, description, location (where lost/found), date, contact method (email/WhatsApp masked)
- Search and filter: by item type, date, location
- Mark item as "Resolved" (reunited) — appears greyed out
- Posts auto-expire and are archived after 30 days
- Notify poster via email if someone claims to have found their item

**Non-Functional Requirements:**
- No personal contact info exposed publicly (masked relay system)
- Moderated for spam — auto-flagged if same user posts > 5 in 24h

---

### Feature 12 — Room & Hostel Guide

**Priority:** P1 (High)

**Description:**  
A detailed guide for each hostel covering maps, contacts, rules, and honest student reviews.

**Functional Requirements:**
- Hostel listing with: name, type (boys/girls), capacity, warden name & contact, caretaker contact
- Floor-wise room layout maps (SVG or image)
- Amenities checklist: WiFi, water cooler, laundry, common room, gym, etc.
- Hostel-specific rules and important dos/don'ts
- Room allocation process explained (step-by-step for freshers)
- **Student Reviews:** Anonymised reviews of each hostel — pros, cons, overall rating

**Non-Functional Requirements:**
- Hostel data updated by admin each academic year
- Reviews moderated; no personally identifiable information

---

### Feature 13 — Senior Connect / Mentorship Portal

**Priority:** P1 (High)

**Description:**  
A structured mentor-mentee matching system connecting freshers with senior students.

**Functional Requirements:**
- Seniors opt in voluntarily, create a mentor profile: branch, year, skills, interests, availability, areas they can help (academics, placements, coding, campus life, etc.)
- Freshers browse mentor profiles (filterable by branch, interest, year)
- Send mentor request with a short message
- Seniors accept/decline requests
- Once connected: in-app messaging (basic) + option to share contact
- Mentorship dashboard: track active mentorships, session notes (optional)
- Ratings after mentorship ends (anonymous)

**Non-Functional Requirements:**
- Max 3 active mentees per mentor (to maintain quality)
- All communications logged for safety (not read by admins unless reported)

---

### Feature 14 — Buy/Sell Marketplace

**Priority:** P2 (Medium)

**Description:**  
A campus-only second-hand marketplace for students to buy and sell goods.

**Functional Requirements:**
- Listing categories: Books, Electronics, Cycles, Furniture, Stationery, Clothing, Miscellaneous
- Each listing: title, photos (up to 5), description, price, condition (New/Like New/Good/Fair), seller hostel, seller year/branch
- Search and filter by category, price range, condition, hostel proximity
- "Make an Offer" — buyer can message seller with a counter-offer
- Mark listing as Sold
- Listings expire after 60 days (seller notified to renew)
- Report suspicious listings

**Non-Functional Requirements:**
- Only verified NIT JSR students can list or purchase
- No payment processing handled by the app — transactions offline
- No external (non-student) sellers

---

### Feature 15 — Anonymous Confession / Shoutout Wall

**Priority:** P3 (Low)

**Description:**  
A fun, moderated space for campus confessions, compliments, and shoutouts.

**Functional Requirements:**
- Post types: Confession, Shoutout, Meme (image), Question
- All posts submitted anonymously
- Moderation queue: all posts reviewed by moderators before going live (target: < 2 hours)
- Community reactions: like, haha, relatable, heart
- Weekly "Top Posts" highlight
- Report button on each post
- No hate speech, no personal attacks, no identifying information — enforced by moderation guidelines

**Non-Functional Requirements:**
- Author identity never exposed, even to admins
- Automated pre-screening with keyword filters before human moderation
- Posts auto-deleted after 30 days

---

### Feature 16 — Campus Event Calendar

**Priority:** P1 (High)

**Description:**  
A unified, filterable calendar aggregating all campus events and important academic dates.

**Functional Requirements:**
- Event types: Fests (Ojass, Culfest), Club Recruitments, Academic Deadlines (fee, exam registration), Exam Schedule, Holiday List, Guest Lectures, Sports Events, Workshops
- Month/Week/List view toggle
- Filter by event type, organising body
- Subscribe to categories → receive email + push notification reminders (1 day before, 1 hour before)
- "Add to Google Calendar" export for any event
- Admin/club coordinators can submit events (moderated)

**Non-Functional Requirements:**
- Calendar syncs with NIT JSR academic calendar CSV/ICS if available
- Push notifications via Web Push API

---

### Feature 17 — Emergency Contacts & SOS Panel

**Priority:** P0 (Critical)

**Description:**  
A prominently placed, always-accessible emergency contact panel for rapid help.

**Functional Requirements:**
- Pinned in the app's bottom navigation bar (never buried)
- One-tap call buttons for: Campus Security, Medical/Dispensary, Chief Warden, Dean of Student Welfare, Local Police (100), Ambulance (108), Women's Helpline (1091)
- Hostel-specific warden contact auto-loaded based on student's hostel (from profile)
- Mental health support resources listed (iCall, Vandrevala Foundation)
- Emergency checklist: what to do in a fire, medical emergency, ragging incident
- **Ragging Reporting:** Anonymous form linked to Anti-Ragging Committee + UGC portal

**Non-Functional Requirements:**
- This panel must load even with poor connectivity (cached offline)
- No login required to view emergency contacts
- Tested on 2G network speeds

---

### Feature 18 — Notice Board Aggregator

**Priority:** P1 (High)

**Description:**  
An automated feed of official NIT JSR notices scraped from the institute website and SAP.

**Functional Requirements:**
- Sources: NIT JSR official website notice section, SAP portal announcements
- Categories auto-tagged: Exam, Fee, Scholarship, Academic, Administrative, Placement
- Search notices by keyword and date range
- Push notification for high-priority notices (tagged by admin)
- Read/Unread state per student
- Archive of past 2 years of notices
- Fallback: admin can manually post notices if scraping fails

**Non-Functional Requirements:**
- Scraper runs every 30 minutes
- Notices stored in DB to ensure availability even if source site is down
- Duplicate detection to avoid re-showing same notice

---

### Feature 19 — Bus & Transport Schedule

**Priority:** P2 (Medium)

**Description:**  
Campus shuttle and local Jamshedpur transport information in one place.

**Functional Requirements:**
- Campus shuttle routes and timetables (if applicable)
- Local transport guide: auto/cab routes to Railway Station, Bistupur, Sakchi, Adityapur, Airport
- Estimated travel times and approximate fares
- Nearest transport pickup points shown on campus map (linked to Feature 01)
- Cab aggregator links: Ola/Uber deeplinks for quick booking
- "Semester start/end travel tips" guide — shared taxis, train bookings, luggage tips
- Community-contributed updates (e.g., "shuttle not running today")

**Non-Functional Requirements:**
- Transport data maintained manually by admin (no live API dependency)
- Community update submissions moderated

---

## 5. Global Non-Functional Requirements

### 5.1 Performance
- First Contentful Paint (FCP) < 1.5 seconds on 4G
- Lighthouse Performance Score ≥ 85
- All images served in WebP format with lazy loading
- API response times < 500ms for all core endpoints

### 5.2 Accessibility
- WCAG 2.1 AA compliance throughout
- Full keyboard navigation support
- Screen reader compatibility (ARIA labels)
- Minimum contrast ratio 4.5:1 for all text

### 5.3 Security
- HTTPS enforced automatically by Vercel (SSL via Let's Encrypt)
- All SAP credentials encrypted at rest (AES-256) before storing in MongoDB
- Rate limiting on all API routes using `upstash/ratelimit` or `next-rate-limit`
- Input sanitisation to prevent XSS and NoSQL injection (Mongoose schema validation + `mongo-sanitize`)
- NextAuth handles CSRF protection automatically for auth routes
- Environment variables (MongoDB URI, Google OAuth credentials, Cloudinary keys) stored in Vercel's encrypted environment variable vault — never committed to Git
- GDPR-aligned data handling (students can delete their account and all associated data)

### 5.4 Responsiveness
- Mobile-first responsive design
- Breakpoints: 375px (mobile), 768px (tablet), 1280px (desktop)
- Touch-optimised UI components

### 5.5 Offline Support (PWA)
- Core pages cached via service worker: Emergency Contacts, Campus Map, Mess Menu, Event Calendar
- Offline banner shown when disconnected
- Background sync for attendance and notice updates

### 5.7 Deployment & CI/CD
- Single Vercel project connected to the GitHub repository
- Auto-deploy on every push to `main` branch (production) and `dev` branch (preview URL)
- Pull request previews automatically generated by Vercel for every PR
- Environment variables configured separately for `development`, `preview`, and `production` in Vercel dashboard
- MongoDB Atlas: separate clusters for dev and production
- Vercel Serverless Function region set to `ap-south-1` (Mumbai) for lowest latency from India

### 5.8 Internationalisation
- English only (Phase 1)
- Hindi support considered for Phase 2

---

## 6. Design System

### 6.1 Branding
- **Primary Colour:** NIT JSR Institutional Blue (`#003366`)
- **Accent:** Gold (`#FFB800`)
- **Background:** Off-white (`#F8F9FA`) / Dark mode: `#0D1117`
- **Font:** Display — *Sora*; Body — *DM Sans*

### 6.2 Component Library
- Custom component library built on top of shadcn/ui + Tailwind CSS
- Shared components: NavBar, BottomNav (mobile), Card, Badge, Modal, Toast, Tabs, SearchBar, EmptyState, LoadingSkeleton

### 6.3 Dark Mode
- System-preference auto-detection
- Manual toggle in settings
- All features fully dark-mode compatible

---

## 7. Admin Panel Requirements

- Separate `/admin` route, accessible only to `admin` role
- Dashboard: active users, uploads pending review, new marketplace listings, unread reports
- Manage users: view, promote role, suspend, delete
- Content moderation queue: notes uploads, confessions, hangout spots, marketplace listings
- Publish/edit/delete official notices
- Update mess menus, placement data, transport schedules, hostel info
- Analytics: daily active users, most visited features, top downloaded resources

---

## 8. Notification System

| Trigger | Channel | Audience |
|---|---|---|
| Attendance drops below 75% | In-app + email | Affected student |
| New notice posted (high priority) | Push + email | All students |
| Club recruitment opens | Push + email | Subscribed students |
| Mentor request received | In-app + email | Senior mentor |
| Mess menu updated | In-app | All students |
| Marketplace item gets an offer | In-app + email | Seller |
| Lost item match found | Email | Original poster |
| Event reminder (1 day / 1 hour) | Push | Subscribed students |

---

## 9. Phased Rollout Plan

### Phase 1 — MVP (Month 1–2)
- Authentication, user profiles
- Campus Map
- Emergency Contacts & SOS Panel
- Notes & PYQs Repository
- Campus Event Calendar
- Clubs Directory
- Basic GPA Calculator

### Phase 2 — Core (Month 3–4)
- Attendance Tracker (SAP integration)
- CGPA Leaderboard
- Mess Menu & Rating
- Hostel & Room Guide
- Placement Statistics
- Notice Board Aggregator
- Semester Roadmap

### Phase 3 — Community (Month 5–6)
- Senior Connect / Mentorship Portal
- Buy/Sell Marketplace
- Lost & Found Board
- Campus Hangout Spots
- Bus & Transport Schedule
- Anonymous Confession Wall
- PWA + Offline Support

---

## 10. Success Metrics

| Metric | Target (6 months post-launch) |
|---|---|
| Registered students | ≥ 60% of total student body |
| Daily Active Users | ≥ 30% of registered users |
| Notes/PYQs uploaded | ≥ 500 resources |
| Mentor connections made | ≥ 200 pairs |
| Avg. session duration | ≥ 4 minutes |
| App crash rate | < 0.5% |
| Lighthouse score | ≥ 85 across all categories |

---

## 11. Out of Scope (Phase 1)

- Live lecture streaming or video content hosting
- Integration with external LMS (Moodle, etc.)
- Faculty-facing features
- Payment gateway for marketplace
- Native iOS/Android app (PWA covers mobile for now)
- Hindi language support

---

## 12. Open Questions / To Be Decided

- [ ] Will SAP integration use an official API (if available) or server-side screen scraping via Puppeteer/Cheerio in a Next.js API route?
- [ ] Who owns and maintains costs — MongoDB Atlas, Vercel Pro plan, domain renewal, Cloudinary? (student body, SWC, or institute?)
- [ ] Which domain registrar and exact domain name? (e.g. `nitjsrguide.in`, `guide.nitjsr.ac.in`, `freshers.nitjsr.ac.in`)
- [ ] Will the institute provide an `@nitjsr.ac.in` subdomain or must a third-party domain be purchased?
- [ ] What is the data retention policy for graduated students' accounts?
- [ ] Should CGPA leaderboard require explicit opt-in or opt-out by default?
- [ ] Can club coordinators self-register, or is it admin-assigned?
- [ ] What is the moderation SLA for confessions (target: < 2 hours)?
- [ ] Should MongoDB Atlas free tier (512 MB) suffice for MVP, or should M10 paid cluster be provisioned from day one?

---

*This document is a living specification. Features, priorities, and timelines may be revised as the project evolves and student feedback is incorporated.*

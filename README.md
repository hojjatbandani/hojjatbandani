<img src="assets/banner.png" alt="Hojjat Bandani, Senior Full-Stack Engineer and Tech Lead. Laravel, React, Vue and Flutter. Products in Arabic and English." width="100%">

I build web and mobile products end to end: Laravel backends, React and Vue front ends, and Flutter apps. That has been my work for 15+ years, 11+ of them in lead roles. Much of it is bilingual Arabic/English, with right-to-left layout designed in from the start.

**[LinkedIn](https://www.linkedin.com/in/hojjatbandani)** &nbsp;·&nbsp; **[hoj.design](https://www.hoj.design/)** &nbsp;·&nbsp; Muscat, Oman

## Live on Google Play

<table>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/hojjatbandani/Mowzoon"><img src="assets/mowzoon.png" alt="Three Mowzoon screens: daily safe-to-spend amount, voice expense entry, and AI spending insights"></a>
<h3>Mowzoon</h3>
<p>AI budget and expense tracker for the Gulf. Log an expense by speaking, scanning a receipt or typing. Works offline.</p>
<p><code>Flutter</code> <code>SQLite</code> <code>PHP</code> <code>LLM</code> <code>OCR</code></p>
<p><a href="https://play.google.com/store/apps/details?id=app.mowzoon">Google Play</a> · <a href="https://www.mawzun.site/en/">Website</a></p>
</td>
<td width="50%" valign="top">
<a href="https://github.com/hojjatbandani/WordGame"><img src="assets/huruf.png" alt="Three Huruf screens: home, an Arabic word puzzle with a letter wheel, and the list of worlds"></a>
<h3>Huruf</h3>
<p>Arabic word puzzle game with 500 levels across 8 worlds, daily challenges and leaderboards. 900+ automated tests, including a simulation of the game economy.</p>
<p><code>Flutter</code> <code>Riverpod</code> <code>Supabase</code> <code>PostgreSQL</code></p>
<p><a href="https://play.google.com/store/apps/details?id=com.huruf.huruf">Google Play</a> · <a href="https://github.com/hojjatbandani/WordGame">Source code</a></p>
</td>
</tr>
</table>

## In development

Two more apps of my own. Neither is released yet, and the code is private.

<table>
<tr>
<td width="50%" valign="top">
<img src="assets/tikallam.png" alt="Three Tikallam screens in Arabic: daily goals, a spoken job interview with the AI tutor, and an English for work course">
<h3>Tikallam</h3>
<p>AI English speaking coach for Arabic speakers. Pick a scenario, talk to a tutor that answers by voice, then see your mistakes explained in Arabic. 177 scenarios, 37 courses from A1 to C1, and 900+ automated tests.</p>
<p><code>Flutter</code> <code>Laravel 13</code> <code>Filament</code> <code>LLM</code> <code>Speech</code></p>
</td>
<td width="50%" valign="top">
<img src="assets/mamshooq.png" alt="Mamshooq logo with its mascot, Captain Azzam, waving, squatting and holding a plank">
<h3>Mamshooq</h3>
<p>Home workouts for the Gulf with Captain Azzam, an AI coach who answers questions and suggests a weekly plan. Nothing changes until the user approves it. 37 exercises and 18 programs, in Arabic and English.</p>
<p><code>Flutter</code> <code>SQLite</code> <code>Firebase</code> <code>TypeScript</code> <code>Claude API</code></p>
</td>
</tr>
</table>

## Laravel code you can read

<p><a href="https://github.com/hojjatbandani/social-media-scheduler"><img src="assets/projects/social-media-scheduler.jpg" alt="Social Media Scheduler, public code. Connected Instagram, YouTube, TikTok, LinkedIn and X channels in a right-to-left Persian interface, with demo data." width="100%"></a></p>

**[Social Media Scheduler](https://github.com/hojjatbandani/social-media-scheduler)** plans, publishes and measures posts on six social networks, with an AI studio that drafts content for approval. Its queue-based engine is built so a lost connection never leads to a blind second post. 1,000+ automated tests.

`Laravel 12` `Vue 3` `Inertia` `Tailwind CSS` `Queues` `OAuth` `Claude API`

## Private projects

This is commercial work. The code belongs to the company and its clients, so the repositories are private and can't be opened. The screens are the real applications, filled with demo data. I'm happy to walk through any of them on a call.

<p><img src="assets/projects/accounting.jpg" alt="Accounting platform, private code. The dashboard on a desktop with invoices, bills, bank and cash, and the Arabic version on a phone." width="100%"></p>

**Accounting platform** for the Omani market, modelled on Odoo: invoices, bills, payments, journals, stock, purchasing, sales, expenses and point of sale, for several companies at once. Every financial write runs in one locked database transaction, and no row can point at another company's data. Arabic and English, desktop and mobile. 1,000+ automated tests.

`Laravel 13` `Vue 3` `Inertia` `TypeScript` `MySQL` `Redis`

<table>
<tr>
<td width="50%" valign="top">
<img src="assets/projects/anvil-retail.jpg" alt="Anvil Retail, private code. A till with a scanned basket on the left and a wall of grocery products on the right.">
<h3>Anvil Retail</h3>
<p>Till and stock system written from scratch, after I audited an older point of sale and documented 35 flaws in it. Stock is an append-only ledger, money is kept in whole minor units, and only the server decides a price.</p>
<p><code>Laravel 13</code> <code>MySQL</code> <code>Tailwind CSS</code></p>
</td>
<td width="50%" valign="top">
<img src="assets/projects/queue.jpg" alt="Queue management, private code. A waiting-room board calling numbers to windows, and the Arabic kiosk where customers choose a service.">
<h3>Queue management</h3>
<p>Customers take a number at an Arabic or English kiosk, and the waiting-room board calls them to a window on screen and by voice. Rebuilt on Laravel 12 from an older Laravel 8 version. The delivery led to a repeat engagement.</p>
<p><code>Laravel 12</code> <code>MySQL</code> <code>Kiosk</code> <code>RTL</code></p>
</td>
</tr>
</table>

### One shop system, adapted to five trades

These started from a Laravel 6 point of sale written by an earlier developer. I brought it up to Laravel 12, redesigned the interface, and extended it for each trade.

<p><img src="assets/projects/boutique.jpg" alt="Boutique shop, private code. The product page in English on a desktop and the Arabic home page on a phone." width="100%"></p>

**Boutique.** An online store on top of the till, so both share one catalogue and one stock count. Arabic and English, colour and size options, delivery rates by city, and card payment through Thawani.

<table>
<tr>
<td width="50%" valign="top">
<img src="assets/projects/retail-pos.jpg" alt="Retail point of sale, private code, filled with a flower shop catalogue: bouquets, plants and gifts, with an invoice on the right.">
<h3>Retail and flower shop</h3>
<p>Branches, bank accounts, customer and supplier payments, and carton and weighing-scale barcodes. Shown here with a flower shop's catalogue.</p>
</td>
<td width="50%" valign="top">
<img src="assets/projects/restaurant-pos.jpg" alt="Restaurant point of sale, private code: an order for table T3 with menu names in English and Arabic.">
<h3>Restaurant</h3>
<p>Tables, takeaway and delivery, kitchen tickets and printers, online orders and shift reports. The floor plan and ordering screens are built in React.</p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<img src="assets/projects/laundry-pos.jpg" alt="Laundry point of sale, private code: services such as dry cleaning and ironing, and a ticket with a ready date.">
<h3>Laundry</h3>
<p>Regular and express prices, ready dates, an order board from drop-off to pick-up, and a WhatsApp message when the order is ready.</p>
</td>
<td width="50%" valign="top">
<img src="assets/projects/salon-pos.jpg" alt="Salon point of sale, private code: services such as hair styling and nail care, with a staff member on each line of the ticket.">
<h3>Salon and spa</h3>
<p>Bookings, a staff member on every service, and services and products on one ticket.</p>
</td>
</tr>
</table>

## More client work

| Project | What I did |
| --- | --- |
| **Multi-branch POS and inventory**<br>Automotive, Oman | Lead architecture and delivery. Offline-first data layer (SQLite syncing to MySQL), so branches keep working through network outages. |
| **Warehouse package monitoring**<br>CCTV computer vision | Improve detection and tracking accuracy on an existing Python and YOLO pipeline that logs packages from live camera feeds. |
| **Healthcare consultation platform**<br>35,000+ members | Architected the platform, which helped raise patient engagement by 85%. |
| **Hotel reservation system** | Built the system: bookings up 65%, page loads 45% faster. |
| **Hezaregan**<br>Real-estate marketplace | Listings with search and filters, agent profiles and an inquiry flow, in PHP and MySQL. |
| **CRM re-engineering** | Absorbed a 50% spike in customers with zero downtime and 40% faster data processing. |

## Tools I work with

| | |
| --- | --- |
| **Backend** | PHP 8, Laravel, Livewire, REST APIs, MySQL, PostgreSQL, Supabase |
| **Frontend** | React, Next.js, Vue.js, Inertia, TypeScript, Tailwind CSS |
| **Mobile** | Flutter, Riverpod, SQLite, in-app purchases, store releases |
| **AI** | LLM APIs in production features, receipt OCR, AI coding agents with specs and code review |
| **Practice** | System design, PHPUnit, code review, CI with GitHub Actions |

## Background

- Led a team of 4 developers that delivered 50+ projects on time and within budget
- Top Rated on Upwork, with a 100% Job Success Score across 40+ projects
- Top Programmer of the Year, Ponisha, 2019
- B.Sc. in Computer Software Engineering

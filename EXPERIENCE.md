# Daniel Cousineau — Experience

> Source of truth extracted from `linkedin.pdf` (LinkedIn experience export, captured 2026-08-26).
> This file is the "core database" — pull from it when tailoring `resume.tex`. Do not trim here; trim downstream.

---

## Ember Hiring — Co-Founder & Head of Engineering

**Type:** Full-time
**Dates:** Mar 2023 – Present (3 yrs 6 mos)
**Location:** New York, United States · Remote

Co-founded a travel-nurse staffing B2B SaaS startup centered on AI-powered candidate-to-job matching; owned technical strategy and execution across product engineering and data systems. Built and led a 3-engineer team (5-person company) as early adopters of LLM-based and agentic AI-assisted development for speed to market; bootstrapped to ~$20K MRR.

In travel nursing, time-to-submission is critical — candidates submitted within 2 hours of a job posting carry a 38% higher likelihood of placement. We specialized in fewer, faster, and more accurate matches so recruiters could take on larger workloads.

Oversaw and collaborated on an LLM matching pipeline:

- Healthcare-tuned models extracting structured facts from recruiter notes, phone & SMS transcripts, and other candidate data.
- Continuous ingestion via integrations with client ATSs (applicant tracking systems) and telephony providers like Dialpad.
- Dynamic cohort segmentation encoding agency-specific rules to surface only actionable candidates.

Built greenfield customer products and internal platform from scratch, including:

- Real-time and batched match notifications via Web Push, Slack, Microsoft Teams, and Email.
- Advanced metrics and reporting for recruiter and agency performance.
- OAuth-secured MCP server letting customers bring their own AI agents to mine matching data for insights.
- AWS multi-account (CloudFormation + CDK); containerized Node.js (Next.js, Fastify) & Python data services on Fargate.

Wore every founder hat — Sales, Customer Success, and Product roadmap driven by direct customer interviews and tight iteration.

---

## OpenJS Foundation — Member, Board of Directors

**Type:** Seasonal
**Dates:** Oct 2021 – Mar 2024 (2 yrs 6 mos)

Occupied the Gold Sponsor board seat on behalf of GoDaddy. Worked with other board members and foundation staff and volunteers to guide budget in a rapidly changing technology world and represented foundation and its members interests at conferences.

---

## GoDaddy — Director of Engineering

**Type:** Full-time
**Dates:** Aug 2020 – Mar 2024 (3 yrs 8 mos)
**Location:** New York, United States · Remote

- Led the UX Platform organization (~15 engineers across the UX Core and Experience Infrastructure teams) as a manager of managers — 2 engineering managers and 1–2 principal engineers reporting directly; fully owned hiring, compensation, and performance management for platforms serving 1000+ engineers across all Business Units and brands.
  - UX Core delivered the multi-brand design system component library — 230 themes across ~18 brands — adopted by ~100% of actively maintained applications across the entire company.
  - Experience Infrastructure (XI) delivered shared navigation UI, internal APIs, and globally distributed CDN assets (Americas, Europe, Asia) to every customer-facing and logged-in property at a 99.99% uptime SLA.
  - Both teams published documentation, ran trainings, and held quarterly roadmap planning with downstream consuming teams.
- Drove ~100% version-upgrade compliance across consuming teams via codemod tooling, adoption dashboards, deprecation policy, and hands-on training — cutting upgrade effort from days to hours and moving teams from chronically lagging to current with zero exceptions, lifting platform satisfaction on annual NPS-style surveys.
- Helped lead company-wide regulatory compliance delivered as inherited platform capabilities — reached 100% WCAG 2.0 AA (ADA) accessibility by baking it into UX Core, and shipped a geo-aware cookie-consent system (CPRA/CCPA, GDPR) through XI.
- Sponsored and ran the Open Source Working Group (GoDaddy's OSPO) — managing the company-wide OSS and inner-source sponsorship budget and policy; integrated the internal WordPress organization into the broader program.
- Partnered with senior leadership on multi-year platform roadmaps and stakeholder alignment across consuming teams.

---

## Rent The Runway — Staff Software Engineer

**Type:** Full-time
**Dates:** Jul 2019 – Jul 2020 (1 yr 1 mo)
**Location:** New York City Metropolitan Area

Lead consumer frontend engineering efforts, focused on encouraging better process and coding discipline. Manage and run the Consumer Platform team — a tiger-team of senior+ engineers responsible for cross-cutting engineering projects and supporting other Consumer Engineering teams. Evaluate and level incoming engineering candidates.

---

## Aalto, Inc. — Founding Engineer

**Dates:** Jan 2018 – Jun 2019 (1 yr 6 mos)
**Location:** Greater New York City Area

Founding Engineer at a venture-backed startup building a private "pocket listings" real estate marketplace (backed by Sequoia; ~$4.3M raised pre–Series A). One of three engineers through a first market launch in Marin County and the seed round.

- Owned the entire consumer-facing frontend end to end: homeowner and buyer onboarding, listing creation and management, listing search and display, and photo galleries; building the surfaces where buyers discovered and evaluated homes.
- Engineered for speed and discoverability from day one: architected a React SSR application for fast first paint, served responsive imagery through a specialized image CDN (imgix), and built social sharing with OpenGraph previews and UTM attribution; the same performance, media, and shareability concerns that define a modern listings experience.
- Drove product and UX through direct customer research, running in-person interviews with both listing agents and homeowners to shape what a privacy-conscious seller would share versus withhold, and how to give buyers enough information to act. Owned the resulting UX and collaborated with the product founder on direction.
- Ran early experiments in listing presentation and trust, including some of the first work on virtual staging and the disclosures around it; balancing compelling home presentation against buyer trust and accuracy.
- Collaborated in architecting and deploying the Kubernetes (GKE) microservices backend alongside the founding backend team, deliberately consolidating services to keep the architecture lean and operable for a small team through launch.

---

## TheMuse.com — Consulting Director of Engineering

**Dates:** Feb 2018 – Apr 2018 (3 mos)
**Location:** New York City Metropolitan Area

Identified and established engineering organization and process improvements for multiple teams, but with a special focus on performance and growth.

---

## BounceX — Director of Engineering, Applications

**Dates:** Oct 2017 – Dec 2017 (3 mos)
**Location:** New York City Metropolitan Area

Got hands-on early and led an emergency team to repair and scale a legacy system — from constant crashing to comfortably handling nearly double prior traffic during Black Friday / Cyber Monday, capping at nearly 12,000 HTTP requests per second to database and Redis backed services. Collected feedback and provided year-end reviews.

---

## Grovo — Director of Engineering, Frontend

**Dates:** Feb 2016 – Aug 2017 (1 yr 7 mos)
**Location:** New York City Metropolitan Area

- As an IC, built the full lesson player architecture from the ground up: data structures for a lesson, and a player/editor architecture with reusable modules for adding new content types in the editor. Used ahead-of-its-time Webpack module splitting to colocate editor and display code in the same modules while shipping only display code to end users.
- Directly managed all Frontend engineers in addition to leading all 3 cross-discipline product-facing pods spanning Backend and Data engineering disciplines — 7 FE engineers total, building a robust SPA utilizing React & Redux, deployed via docker to a Mesos+Marathon microservice cluster.
- Promoted two senior engineers into their first Engineering Manager roles, becoming a manager of managers while delegating increased architectural and organizational responsibility.
- Spearheaded adoption of more formal (agile) project management processes across entire Engineering org.
- Established bug triage processes across entire Engineering org in collaboration with the Customer Success teams to improve reporting and intake procedures.
- Maintained communication with executive stakeholders during product ideation and design phases.

---

## Croscon — Senior Engineer / Engineering Manager

**Dates:** Jun 2013 – Feb 2016 (2 yrs 9 mos)
**Location:** New York City Metropolitan Area

Performed primary engineering on software projects, hired and grew team from 3 to 11 engineers as a boutique engineering consultancy while mentoring junior developers. Projects ranged from:

- Ensured high performance and on-time delivery for highly visible marketing projects for Google Zoo, including an interactive video builder for the Lay's "Do Us A Flavor" campaign and the Glade "Museum of Feelings" website.
- Architected and built SPA e-commerce applications for clients, acting as their startup's first engineering team.
- Large scale Python queue-based workers for tasks ranging from data collection to large scale batch OpenCV/Tesseract OCR analysis, including an interface to identify and correct failed scans. Included Flask-based web applications for system interfaces.
- Single page application architecture in Backbone.Marionette, with a mind for high performance.
- Single page application architecture in React + Flux, with efficient ES7 builds using Webpack and Babel.
- Direct in-person client work to ensure project requirements were documented and needs were met.
- Triage for projects with aggressive deadlines.
- Project planning and engineering specification documentation, from initial specs through weekly check-ins.

---

## Self-Employed — Consultant/Contractor

**Dates:** Jul 2009 – Jun 2013 (4 yrs)

Consultant and contractor for various companies such as:

- **Orthochronos Forecasting, LLC:** Built and maintained web application infrastructure as a part of a team, retained for maintenance and upgrades. Work included recurring billing profiles with PayPal and a Python-powered data importation daemon. Migrated datastore and AMF service to MongoDB.
- **Blue Parabola:** Helped build out custom Drupal design and module work for a high profile website.
- **Moverati:** Continued to help maintain and update the Moverati infrastructure.

---

## Splash Media — Software Wizard

**Dates:** Feb 2012 – May 2013 (1 yr 4 mos)
**Location:** Addison, TX

Core developer on SplashCube and Splash Media U as well as other various new project initiatives. Built and maintained application and server infrastructure consuming data from 5 social networks on anywhere from an hourly to a near-realtime basis for hundreds of accounts, utilizing queue-based architectures to increase throughput and resiliency. Refactored frontend to use Backbone.js and developed streaming services and consumption using Node.js and Socket.io. Helped implement and maintain bleeding-edge techniques for clean and high quality codebases, from Composer, Vagrant, and Puppet for consistent developer environments; to Fabric for deployment automation.

---

## RAPP — Interactive Software Engineer

**Dates:** Mar 2011 – Jan 2012 (11 mos)
**Location:** Irving, TX

- Built an ADDY award winning interactive Movie Memory Wall using Python & JavaScript for AMC Theatres, for use in booths at public events such as their Comic-Con San Diego after-party and the 2011 Emmy Awards.
- Worked on other various interactive experiments and pitches.

**Media:** AMC Stubs Memory Wall (2011 ADDY Award Winner) — Built the ADDY Award Winning AMC Stubs Memory Wall.

---

## Spaz — Contributor

**Dates:** 2010 – 2012

Open source Twitter client for Desktop and WebOS devices (both the Palm Pre and the HP/Palm TouchPad).

---

## Moverati — Developer

**Dates:** Sep 2010 – Mar 2011 (7 mos)

Develop and maintain web presence using Zend Framework, Symfony DI, and Doctrine 2.0. Helped migrate storage to Amazon S3. Maintained front-end interactivity with jQuery and integrated authentication with Facebook connect. Developed new product features and ensured site scaled with spikes in traffic during events such as the NFL Super Bowl Experience 2011. Developed mobile experience using jQuery Mobile, enabling the registering and viewing of videos and photos from iPhone, Android, and WebOS devices.

---

## Texas A&M University, Division of Student Affairs Department of IT — Senior Software Applications Developer

**Dates:** Apr 2009 – Sep 2010 (1 yr 6 mos)
**Location:** College Station, TX

Maintain and upgrade legacy applications. Develop a growing Drupal 6 multi-site install. Develop custom Zend Framework 1.10 and Doctrine 1.2 applications. Migrated work environment to Mercurial. Developed Python-powered daemon to import student/schedule information to be provided through a JSON-RPC interface.

---

## Net Perspective — Senior Software Engineer

**Dates:** May 2007 – Jan 2009 (1 yr 9 mos)

- Manage software projects. Updated internal MVC framework, eventually replaced it and adopted the Zend Framework and Doctrine (ORM). Also introduced source control (SVN) and automated the deployment process with Phing and DBDeploy.
- Developed several ecommerce sites from the ground up using PayPal as the credit card processor, including sites that used PayPal's new recurring payment features.

---

## Texas A&M University Real Estate Center — IT Assistant

**Dates:** Feb 2006 – Mar 2007 (1 yr 2 mos)

Maintain website and intranet in ASP 2.0 (VBScript) and MSSQL server.

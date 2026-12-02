# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Users

Owners and organizers in and around Utah County: small local shops and service
businesses, clubs, nonprofits and events. Most are not technical. They usually
arrive after Blake has walked in or emailed them, often on a phone, and want to
know quickly who this is, whether the work is any good, what it costs and how to
reach a person.

## Product Purpose

Jones Uncommon is one person, Blake Jones, who builds and looks after websites
for small organizations. This site is the proof for that pitch. It succeeds when
a visitor calls or texts (208) 550-7477.

## Positioning

An effective website that does real work for the business, from a real local
person who picks up, without agency prices. Never described as "cheap". Hosting,
security and backups are bundled, so there are no surprise bills.

## Operating Context

Visitors compare against doing nothing, a DIY builder, or a local agency. The
site may be opened right after an in-person visit, on a phone, in a shop.

## Capabilities and Constraints

- Offers: a website on a monthly plan, Growth plans that also keep up the Google
  profile and reviews, and a one-time handoff to own it. Prices and limits live
  in the private `ops` repo (`ops/design/offering-and-pricing.md` and
  `client-agreement.md`); copy on this site must match them.
- The owner can edit their own site.
- No promise of search rankings, calls or review counts. No unlimited revisions
  or custom features the agreement does not cover.
- Jekyll with section blocks edited in Sveltia CMS, static on Cloudflare. Every
  block field is declared in `admin/config.yml`.
- Colour only in `:root` of `css/styles.css`. Self-hosted fonts. Extensionless
  links. `bundle exec jekyll build`, then `ruby check.rb`, before every push.
- CSS-only motion under 300ms, honouring `prefers-reduced-motion`. No React,
  GSAP or UI kits. No Fontshare fonts until the licence is checked.
- No contact form.
- Live at https://jonesuncommon.com/ (registered 2026-11-30; the old
  workers.dev address also still serves).

## Brand Commitments

- Name: Jones Uncommon. Location: Utah County.
- Voice: plain, "we" and "us" (2026-11-30), a neighbour who does this for a living. Short and
  convincing.
- Tone: professional, never playful.
- The look is designed for each business, starting with this one.
- Current direction (picked 2026-11-30): The Feature Story, a local business
  magazine spread. The slate/rust/Lora and Painted Window looks are retired.

## Evidence on Hand

- WWCA, a live client site (wwcashow.com), with before and after screenshots
  (`images/wwca-before.webp`, `images/wwca-after.webp`).
- WWCA Lighthouse on 2026-09-20: desktop 100/100/100/100, mobile
  98/100/100/100. Kept as a record; not shown on the site as a selling point.
- Spec builds for local businesses exist but are not shown without the owner's
  OK.
- Missing: a client testimonial, a photo of Blake, Blake's own read of the copy.

## Product Principles

1. Show the work, large, before describing it.
2. Say what and where in the first screen.
3. One next step everywhere: call or text.
4. Only claim what can be shown. No invented testimonials, quotes or biography.

## Accessibility & Inclusion

Mobile first, Lighthouse accessibility 100 and mobile performance 95 or better,
readable by older owners on a phone, full use without motion.

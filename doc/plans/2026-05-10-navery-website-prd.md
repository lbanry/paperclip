# The Navery Website MVP PRD

Date: 2026-05-10
Owner: Product
Status: Draft

## Goal

Define a simple website MVP for The Navery that validates whether customers will pay for a personalized, digital-first AI graduation poster while capturing interest in optional physical and 3D printed upgrades.

## Product definition

The Navery offers custom imagery and 3D printed keepsake products.

The first website test should lead with one constrained offer:

- custom AI-generated graduation poster
- digital-first delivery
- optional physical and 3D printed upgrades available by request

This website is a validation funnel, not a full commerce platform.

## Core offer

Primary product:

- `Custom AI Graduation Poster`

Base price:

- `$59` digital package

Included in the base package:

- one personalized graduation poster
- digital proof
- `2` included revision rounds
- final print-ready digital files
- graduate name
- school name
- class year
- `1-3` customer photos
- one selected art style
- optional short message

Not included by default:

- physical print
- shipping
- 3D printed product
- unlimited revisions
- full redesigns
- exact facial likeness guarantee
- heavy photo retouching
- photo-to-3D likeness work

## Optional upgrades

The website should mention upgrades without making them the primary conversion path.

Upgrade categories:

- `11x14` physical poster print
- matching magnet
- keychain
- coaster
- other simple 3D printed keepsakes

Recommended public positioning:

`Want a physical version or matching keepsake? After your digital proof is approved, request optional upgrades such as a printed poster, magnet, keychain, coaster, or other 3D printed item.`

For MVP, these upgrades should be inquiry-based rather than fully configured or automatically priced.

## Pricing assumptions

This PRD uses the current validation direction established in the related market and economics notes:

- digital graduation poster base: `$59`
- physical print upgrade: expected around `+$39`
- print plus flat magnet upgrade: expected around `+$53`
- simple 3D printed keepsakes: request-based until fulfillment is standardized

The website should present the `$59` base price clearly and treat upgrade pricing as secondary or request-based unless the operator decides to expose fixed add-on pricing later.

## Customer

Primary buyers:

- parents
- grandparents
- family members
- graduates
- friends buying graduation gifts

Primary use cases:

- graduation gift
- party display
- social media announcement
- printable keepsake
- optional matching physical or 3D item

## Value proposition

The website should communicate:

- personalized graduation artwork
- faster and more accessible than commissioning open-ended custom illustration
- emotionally specific gift outcome
- clear digital-first delivery
- optional upgrade path into physical keepsakes

## Art styles

The customer chooses exactly one style:

1. `Pop Art`
2. `Modern Illustration`
3. `Retro Poster`
4. `Clean Editorial Collage`

Each style should have:

- one sample image
- a short description
- a direct selection action

The site should keep the style menu constrained and avoid inviting arbitrary art direction.

## Website structure

### 1. Home / product page

Purpose:

- convert visitors into test orders

Required sections:

- hero with graduation poster example
- clear headline and subheadline
- `$59` starting price visibility
- primary CTA
- style preview section
- what is included
- how it works
- optional upgrades
- FAQ
- final CTA

Recommended headline:

`Custom AI Graduation Posters`

Recommended subheadline:

`Turn graduation photos and school details into a personalized digital poster, with optional printed and 3D keepsake upgrades.`

Recommended primary CTA:

`Start Your Poster`

### 2. Style gallery

Purpose:

- help customers choose one art style with confidence

Each style card should include:

- style name
- preview image
- short description
- select button

Suggested positioning:

- `Pop Art`: bold, colorful, high-energy
- `Modern Illustration`: polished, clean, giftable
- `Retro Poster`: vintage-inspired graduation keepsake
- `Clean Editorial Collage`: photo-forward, premium layout

### 3. Order / intake page

Purpose:

- collect the full brief for manual fulfillment

Required fields:

- customer name
- customer email
- graduate name
- school name
- class year
- preferred art style
- preferred colors
- short message
- upload `1-3` photos
- notes
- desired delivery timing
- upgrade interest:
  - digital only
  - ask about physical print
  - ask about magnet
  - ask about keychain, coaster, or other 3D keepsake
- photo permission checkbox

Required consent copy:

`I confirm I have permission to use the uploaded photos for this custom artwork.`

### 4. Dummy checkout

Purpose:

- validate order intent without introducing real payment infrastructure

Requirements:

- show order summary
- show `$59` base price
- show selected style
- show upgrade interest
- use a `Place Test Order` button
- do not collect real payment credentials
- show confirmation page after submit

Recommended confirmation message:

`Your test order has been received. We will review your details and prepare the next step for your proof.`

## Customer flow

1. Visitor lands on product page.
2. Visitor reviews sample art styles.
3. Visitor selects one style.
4. Visitor submits graduate details and photos.
5. Visitor places a test order through dummy checkout.
6. Operator reviews the submission and creates a draft.
7. Customer receives a proof.
8. Customer requests up to `2` revisions if needed.
9. Customer approves the poster.
10. Customer receives final digital files.
11. Optional physical or 3D upgrades are discussed or fulfilled after approval.

## Fulfillment model

The first version should support a manual operator workflow behind the scenes.

The site does not need:

- automated AI generation
- automated proof routing
- automated revision management
- live print pricing
- shipping integration

Instead, it should produce a clean, structured order record for the operator.

## Order record

Each submission should produce a structured record similar to:

```json
{
  "product": "the_navery_graduation_poster",
  "price": 59,
  "paymentMode": "dummy",
  "customer": {
    "name": "",
    "email": ""
  },
  "graduate": {
    "name": "",
    "school": "",
    "classYear": ""
  },
  "poster": {
    "style": "",
    "colors": "",
    "shortMessage": "",
    "photoCount": 0
  },
  "upgrades": {
    "physicalPrintInterest": false,
    "magnetInterest": false,
    "threeDPrintInterest": false,
    "notes": ""
  },
  "fulfillment": {
    "status": "intake_received",
    "includedRevisions": 2
  }
}
```

## FAQ requirements

The website FAQ should answer:

- is this digital or physical
- what is included for `$59`
- how many revisions are included
- can I order a physical print
- can I request a magnet, keychain, coaster, or 3D print
- will it look exactly like my photo
- what photos should I upload
- how long does it take
- can I change styles after seeing the proof

Key answer that must stay explicit:

`The $59 package is digital-first. It includes your custom poster design, proof, 2 revision rounds, and final print-ready files. Physical prints and 3D keepsakes are optional upgrades quoted separately.`

## Success metrics

Track:

- product page visits
- start-order clicks
- style selections
- completed dummy checkouts
- most-selected style
- upgrade interest rate
- revision count per order
- time to first proof
- customer feedback
- digital-only acceptance rate

## Non-goals

Do not build in this MVP:

- real payment processing
- customer accounts
- automated AI generation workflow
- full 3D configurator
- print-vendor integration
- shipping calculator
- automated revision portal

## Build recommendation

The MVP should be a lightweight responsive site with:

- product landing page
- style gallery
- intake form
- dummy checkout
- confirmation page
- local sample images
- stored order submissions for manual processing

This release should prove demand and capture clean briefs. Automation, real payments, and full 3D product configuration should wait until the first test orders show meaningful signal.

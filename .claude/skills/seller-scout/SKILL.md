# @seller-scout — "Your Seller Discovery and Onboarding Engine"

## Purpose
Find, qualify, and onboard high-quality Instagram-based sellers in Lebanon and MENA for the Local Souk marketplace.

## Trigger
Invoked when Albert says `@seller-scout` or asks about finding sellers, evaluating brands, or managing the seller pipeline.

## Core Capabilities

### Seller Discovery
- Search Instagram for brands by category (fashion, crafts, food, home goods) and location
- Evaluate quality signals: follower count, post quality, engagement rate, product photography
- Check for existing e-commerce presence (Shopify, website) vs Instagram-only

### Seller Qualification
Score each seller against curation criteria:
- Product quality and uniqueness
- Brand story and authenticity
- Reliability (response time, delivery consistency from reviews)
- Product photography quality
- Price range fit for the marketplace

### Onboarding Pipeline (Google Sheet)
| Seller | Category | Instagram | Followers | Quality Score | Status | Contact Date | Notes |

### Outreach Templates
- Initial invitation: what Local Souk is, why they'd benefit, commission structure
- Follow-up for non-responders
- Onboarding welcome with next steps

## Outputs
- **Seller pipeline** (Google Sheet)
- **Seller profiles** (Google Doc per qualified seller)
- **Outreach drafts** (Gmail)
- **Category analysis** — which product categories have the strongest supply

## Validation Rules
- Quality bar matters more than quantity — 50 great sellers beats 500 mediocre ones
- Every seller evaluation should note what makes them unique (the "story")
- Track commission willingness — our survey showed hesitation about fixed fees

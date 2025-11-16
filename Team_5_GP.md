# Deliverable 1.1

**Developer:** Avi Katare  
**Product Owner:** Zihan Li  
**Scrum Master:** Landon Gerth

## Features

### Epic 1: API

- **Feature 1:** See member data
- **Feature 2:** See historical data of customer Orders
- **Feature 3:** See past customer reviews
- **Feature 4:** See All Nearby Location

### Epic 2: Website

- **Feature 1:** Homepage displays general information
- **Feature 2:** User login portal
- **Feature 3:** Menu Display and locations
- **Feature 4:** Show member loyalty points for reward redemption

### Epic 3: Chatbot

- **Feature 1:** FAQ (locked out of account, password reset, refund)
- **Feature 2:** Provide restaurant location assistance
- **Feature 3:** Provide previous order information

---

## API User Stories

### Feature 1: See member data

#### User Story 1: As the product owner, I want to see which members have the most loyalty points.

**Acceptance Criteria:**
- API endpoint returns a list of members ordered by total loyalty points (highest to lowest).
- Each record includes member ID, name (or alias), email, and total points.
- Endpoint supports a limit parameter to control how many top members are returned (e.g., top 10, top 100).

#### User Story 2: As an analyst, I want to see which member zip code has the highest order percentage

**Acceptance Criteria:**
- API calculates total orders and distinct members per zip code.
- Endpoint returns a ranked list of zip codes by order percentage
- Response includes zip code, number of members, number of orders, and calculated percentage.

#### User Story 3: As an analyst, I want to see where I can open future locations based on customer concentration.

**Acceptance Criteria:**
- API aggregates customer counts by geographic area (zip code, city, or defined radius).
- Response includes area identifier, number of active customers, order volume, and distance to nearest store.
- Endpoint supports clustering or heatmap-style aggregation (e.g., radius or grid size parameter).
- Endpoint supports filters by time period, membership status, and channel (online vs in-store orders).

#### User Story 4: As an analyst, I want to know the typical age and generation of our customers.

**Acceptance Criteria:**
- API endpoint returns aggregated age statistics (mean, median, mode, min, max).
- Response includes age buckets mapped to generations (e.g., Gen Z, Millennial) with proportions.
- Endpoint includes data freshness info (last updated timestamp).
- Endpoint supports filters by store, region, and time period.
- Personally identifiable data (DOB, names) is not exposed—only aggregated statistics. (maybe not)

### Feature 2: See historical data of customer Orders

#### User Story 1: As the product owner, I would like to know the willingness to pay for each order.

**Acceptance Criteria:**
- API calculates a willingness-to-pay (WTP) metric for each order using a documented formula.
- Response includes order ID, customer ID, actual price, discount, and WTP estimate.
- Endpoint supports filters by time period, product category, and channel.

#### User Story 2: As the product owner, I want to see which items is being sold the most and being sold the least.

**Acceptance Criteria:**
- Endpoint returns item-level sales counts and revenue for a given time period.
- Response lists items sorted by units sold (desc or asc via parameter).
- API supports top_n and bottom_n parameters to return best and worst sellers.
- Response includes item ID, name, category, units sold, revenue, and % of total sales.
- Endpoint supports filters by store, region, and channel.

#### User Story 3: As a store manager, I want to see the time of day that customers most frequently order from my store.

**Acceptance Criteria:**
- Endpoint groups orders by time-of-day buckets (e.g., hourly or configurable interval).
- Response includes store ID, time bucket, order count, and percentage of daily orders.
- API supports filters by date range and day-of-week.

#### User Story 4: As an analyst, I want to see which platform customers are most frequently ordering from. (in person, online, etc.)

**Acceptance Criteria:**
- Orders are tagged with a standardized platform/channel field (e.g., in-store, mobile app, web, delivery partner).
- Endpoint aggregates order counts and revenue by platform.
- Response includes absolute counts and percentage share per platform.
- Endpoint supports filters by region, store, and time period.
- API can return data sorted by volume or revenue.

### Feature 3: See past customer reviews

#### User Story 1: As a product manager, I want to see the most common complaints from reviews.

**Acceptance Criteria:**
- Reviews endpoint processes text to categorize sentiment and complaint topics (e.g., taste, wait time, staff, price).
- Response returns top complaint categories with counts and percentages.
- Endpoint supports filters by store, region, time period, and rating score.

#### User Story 2: As a store manager, I want to see where we can improve our customer service and experience.

**Acceptance Criteria:**
- API returns a scorecard per store (e.g., average rating).
- Response highlights top 3 problem areas per store based on reviews and survey data.
- Endpoint supports comparison of a store to the regional average.
- API includes trend data (e.g., last 3 months vs previous 3 months).

#### User Story 3: As a regional manager, I want to see the stores that have the lowest reviews on average.

**Acceptance Criteria:**
- API returns average rating per store over a specified time period.
- Response includes store ID, name, location, average rating, and review count.
- Endpoint supports sorting by average rating ascending and limiting by top_n.
- Endpoint supports regional filters (region, city, country).

#### User Story 4: As hr, I want to find the employees that are most cited for good service in customer reviews.

**Acceptance Criteria:**
- Reviews text is analyzed for employee names or IDs using a consistent mapping.
- Endpoint returns employees with counts of positive mentions and associated average store rating.
- Endpoint supports filters by time period and region.

### Feature 4: See All Nearby Location

#### User Story 1: As a developer, I want to properly recommend locations based on customer location

**Acceptance Criteria:**
- API accepts a customer coordinate or address and returns nearby store locations.
- Response includes store ID, name, address, distance, and estimated travel time.
- Results are sorted by distance ascending by default.

#### User Story 2: As a regional manager, I want to see how distance between locations impacts store performance

**Acceptance Criteria:**
- API calculates pairwise distances between stores in a region.
- Response includes performance metrics per store (e.g., revenue, orders, utilization).
- API supports filters by region and time period.
- Results can be exported or consumed in BI tools (standard JSON or CSV schema).

#### User Story 3: As a manager, I want to see the average distance between customers location and our stores.

**Acceptance Criteria:**
- For each store, API computes average, median, and distribution of customer distance.
- Response includes store ID, name, and distance metrics.
- Data handling respects privacy (only aggregated distances, not individual addresses).

#### User Story 4: Based on customer location, I want to see where to open new locations.

**Acceptance Criteria:**
- API clusters customer locations and identifies areas with high demand but low proximity to existing stores.
- Response includes recommended areas (coordinates or zip codes) with estimated customer counts and demand.
- Endpoint supports constraints such as minimum distance from existing stores and region boundaries.

---

## Epic 2: Website

### Feature 1: Homepage displays general information

#### User story 1: As a user, I want a login/member button to see how many points I have and if I can redeem them.

**Acceptance Criteria:**
- Login/member button is visible in the site header on desktop and mobile.
- After login, user dashboard shows current points balance and point expiry date (if any).
- Dashboard clearly lists items available for redemption with required points.
- If user is not logged in, clicking the button leads to login/registration.
- Data is fetched via secure API and loads under 2 seconds.

#### User story 2: As a customer, I want to see any new coffee or item releases.

**Acceptance Criteria:**
- "New Releases" section is visible on the homepage and menu page.
- Items flagged as "new" in the catalog API appear automatically in this section.
- Each new item card shows name, brief description, release date, and price.
- Items disappear from "new" section after a configurable period or when flag removed.

#### User story 3: As a customer, I want to see any running promotions or discounts.

**Acceptance Criteria:**
- Promotions banner or section is displayed prominently on homepage and offers page.
- Promotions API returns current and upcoming offers with start and end dates.
- Expired promotions are not shown or clearly marked as expired.
- Each promotion shows basic conditions (e.g., spend threshold, eligible items, channels).

#### User story 4: As a customer I want to know information about the sourcing process for coffee beans, and how the coffee is made.

**Acceptance Criteria:**
- "Our Coffee" / "Sourcing" page is accessible from main navigation.
- Page content includes origin regions, sustainability info, and roasting/brewing process.
- Content is manageable via CMS or configuration, not hard-coded.
- Page is mobile-responsive and meets basic accessibility standards.

### Feature 2: User login portal

#### User Story 1: As a user I want to reset my password when I forget my current.

**Acceptance Criteria:**
- Login screen includes a "Forgot password?" link.
- Clicking the link allows user to request a reset via verified email or SMS.
- Reset token is time-limited and one-time use.
- User is required to set a new password that meets security rules.
- User receives clear success/failure messages throughout the process.

#### User Story 2: As a user I want the website to remember my login information on my home device.

**Acceptance Criteria:**
- Login form includes a "Remember me" or "Keep me signed in" option.
- When selected, user remains logged in for a configurable period unless they log out.
- Persistent sessions use secure cookies or tokens with proper encryption.
- Feature is disabled automatically on shared/public devices when browser setting is flagged.

#### User Story 3: As a user, I would like to create an account with my email to earn points on future purchases.

**Acceptance Criteria:**
- Sign-up form collects at minimum email, password, and consent to terms/privacy.
- Account creation triggers verification email with confirmation link.
- Only verified accounts can accumulate or redeem loyalty points.
- Duplicate email registrations are prevented with a clear error message.
- Successful sign-up logs the user in and shows an onboarding/loyalty overview.

#### User Story 4: As a user, I want to update my personal information (password, email, address, etc.)

**Acceptance Criteria:**
- Authenticated users can access "Account Settings" from navigation.
- Users can edit and save personal fields: name, email, addresses, phone, password.
- Sensitive changes (email, password) require re-authentication.
- Changes are persisted via secure API and reflected on next login.
- User sees confirmation message and error handling for invalid data.

### Feature 3: Menu Display and locations

#### User Story 1: As a customer, I want to see the closest coffee shop location to me.

**Acceptance Criteria:**
- UI prompts user to allow location access or enter a location manually.
- Nearby store list or map is displayed, sorted by distance.
- Each store shows name, address, hours, and contact details.
- Feature works on both mobile and desktop with responsive layout.

#### User Story 2: As a customer, I want to see the most popular/signature drinks.

**Acceptance Criteria:**
- "Popular / Signature" section on menu page queries API for items flagged as "signature" or with top sales.
- Each item shows name, basic description, and price.
- Section supports sorting by popularity, rating, or newness.
- Items link to full detail pages (nutrition, sizes, etc.).
- Section adjusts based on user region (different signatures allowed).

#### User Story 3: As a customer, I want to see the calories/nutrition for each drink.

**Acceptance Criteria:**
- Each drink detail page shows calories and key nutrition info per size.
- Nutrition data is retrieved from a dedicated API or nutrition table.
- Units (kcal, grams, etc.) are clearly labeled and consistent.
- UI indicates if values are estimates or can vary with customization.
- Feature meets any relevant nutritional labeling regulations for covered regions.

#### User Story 4: As a customer, I want to see the prices and sizing for each drink/item.

**Acceptance Criteria:**
- Menu pages display available sizes (e.g., small/medium/large) with respective prices.
- Drink detail page shows size in fl oz / ml where applicable.
- Prices are pulled dynamically from pricing API so updates don't require code changes.
- Out-of-stock sizes are visibly disabled or hidden.
- Any regional price differences are correctly applied based on user's location/store.

### Feature 4: Show member loyalty points for reward redemption

#### User Story 1: As a customer, I want to know how many points I need to redeem certain items.

**Acceptance Criteria:**
- Rewards catalog endpoint returns items with required points per item.
- UI shows "X points to redeem" next to each eligible reward.
- If user is logged in, items that are redeemable are clearly highlighted.
- Items that cannot be redeemed due to insufficient points show remaining points needed.
- Catalog reflects changes to redemption rules in real time.

#### User Story 2: I want to be notified when I have enough points to redeem an item.

**Acceptance Criteria:**
- System compares member point balance against redemption thresholds after each transaction.
- When threshold is met, user receives at least one notification channel (email, app, or SMS per preference).
- In-app banner or badge appears indicating new reward eligibility.
- Notification message clearly shows which items are now redeemable.
- Users can opt in/out of these notifications in account settings.

#### User Story 3: As a member, I want to know my past and most frequently ordered items or easy reordering.

**Acceptance Criteria:**
- Order history page shows list of past orders with date, store, and items.
- "Favorites / Frequently Ordered" section surfaces items ordered most often.
- Each item/order has a "Reorder" or "Add to cart" shortcut.
- Data is filterable by time period (e.g., last month, last 6 months).
- Feature is only accessible to authenticated members.

#### User Story 4: As a customer, I want to see which drinks and items are popular among other members.

**Acceptance Criteria:**
- API aggregates item popularity specifically among loyalty members.
- Menu highlights "Member favorites" with clear label.
- Each item card shows a popularity indicator (e.g., "Top 10% among members").
- Popularity updates nightly or at defined frequency.
- Personal data is not exposed; only aggregate stats.

---

## Epic 3: Chatbot

### Feature 1: FAQ (locked out of account, password reset, refund)

#### User Story 1: As a customer I want to know who I can contact when my order is incorrect.

**Acceptance Criteria:**
- "Help / Support" link is available from order confirmation and order history pages.
- Page or chatbot provides contact methods (phone, email, form, or chat) based on location.
- Pre-filled form includes order ID and basic order details.
- Support hours and expected response time are clearly displayed.
- Confirmation message is shown after a support request is submitted.

#### User Story 2: As a user, I want easy access to chatbot access.

**Acceptance Criteria:**
- Chatbot entry point (icon or button) is visible on all main pages.
- Chatbot opens in a responsive widget on desktop and mobile.
- Initial chatbot menu shows common topics (orders, account, locations, loyalty).
- Chat history persists for the current session.
- Chatbot can escalate to human support with a clear handoff path.

#### User Story 3: As a user, I want assistance with account recovery (password).

**Acceptance Criteria:**
- Chatbot recognizes intents like "forgot password" and "can't log in."
- Bot guides user to password reset flow with secure links (no passwords in chat).
- Bot validates identity via safe steps (email or SMS confirmation, not security answers in plain text).
- Chat transcripts do not store sensitive reset tokens.
- Bot confirms when reset email/SMS has been sent.

#### User Story 4: As a user, I want assistance with loyalty points reward redemption.

**Acceptance Criteria:**
- Chatbot can explain how points and redemption work when asked.
- For logged-in users, bot can read current point balance via secure API.
- Bot can list a few redeemable items and link to rewards catalog.
- Bot handles common issues (points not posting, reward not applying) with guided steps.
- If issue persists, bot offers to create a support ticket with order/member details.

### Feature 2: Provide restaurant location assistance

#### User Story 1: As a customer, I want assistance in locating a coffee shop.

**Acceptance Criteria:**
- Chatbot can ask for user's location (city, zip, or use device location with consent).
- Bot replies with nearest locations and addresses in text plus optional map link.
- Bot includes opening hours and distance in each response.
- Bot can filter by features (drive-thru, wifi, etc.) if supported.
- Bot handles invalid or ambiguous locations by asking clarifying questions.

#### User Story 2: As a user, I want chatbot guidance to driving to a local coffee shop.

**Acceptance Criteria:**
- After selecting a store, bot can provide a link to preferred map app (Google/Apple/other) with destination pre-filled.
- Bot can display basic step-by-step directions in text, if map link not supported.
- User can change starting location (home, current, other address).
- Bot clearly states any limitations (e.g., directions may not reflect live traffic).
- Feature works on mobile and desktop.

#### User Story 3: As a customer, I want to see which locations near me are running promotion.

**Acceptance Criteria:**
- Chatbot can query promotions API filtered by user's region and proximity.
- Bot returns list of nearby stores with active promotions and promo descriptions.
- Response includes expiration dates and key conditions for each promotion.
- If no promotions exist nearby, bot communicates this clearly.
- Bot can link to full promotions page for more details.

#### User Story 4: As a customer, I want the chatbot to tell me which locations will be most busy at a certain time.

**Acceptance Criteria:**
- Bot accepts a desired time and date and user's location or chosen store.
- API returns forecasted busyness levels (e.g., low/medium/high or numeric score).
- Bot presents comparison of a few nearby stores so user can pick less busy option.
- If forecast data is unavailable, bot falls back to typical patterns or explains limitation.
- Forecast model and update frequency are documented for operations.

### Feature 3: Provide previous order information

#### User Story 1: As a customer, I want the chatbot to give me information to track previous order history.

**Acceptance Criteria:**
- For authenticated users, chatbot can list recent orders with date and store.
- Bot can filter orders by time period or store when asked.
- Bot provides quick actions like "reorder this" or "show details."
- Bot respects privacy by not exposing orders for non-logged-in users.
- Underlying API enforces access control by member ID.

#### User Story 2: As a customer, I want to see drinks and recommendation that are most similar to my previous order.

**Acceptance Criteria:**
- Bot can analyze last order (or a selected order) and fetch similar items via recommendation API.
- Response includes at least 3 recommended items with brief reasons (e.g., "similar flavor," "same roast level").
- Recommendations consider dietary or preference flags if available.
- Each recommendation includes a link or button to add to cart.
- Model or rules for similarity are documented and can be tuned.

#### User Story 3: As a customer, I would like to get a description of certain drinks/items that interest me

**Acceptance Criteria:**
- Bot can look up any menu item by name or partial name.
- Response includes item description, flavor notes, size options, and key ingredients/allergens.
- Bot handles ambiguous names by offering a list of possible matches.
- Bot gracefully handles items that are seasonal or unavailable.
- All descriptions are pulled from a single source of truth (menu API/CMS).

#### User Story 4: As a customer, I would like to know differences between sizes. (Price change, calorie change, fl oz change.

**Acceptance Criteria:**
- Bot can retrieve size-specific data (volume, price, calories) for any menu item.
- Bot returns a concise comparison table or bullet list of each size.
- Response clearly highlights incremental differences (e.g., "+$0.50 for +4 fl oz and +60 kcal").
- Data is consistent with what is shown on menu/detail pages.
- Bot handles items that come in only one size with an appropriate message.


# MrStore-eCommerce-Nextjs-StoreFront-Add-ons-Mob
High-performance multistore e-commerce storefront built with Next.js, React, and TypeScript. It connects to the Modulux backend via REST API to deliver a fast, SEO-friendly online shopping experience for your customers. With built-in multi-branch support, customers can select their preferred store location and shop from branch-specific catalogs with independent stock and pricing. From product browsing to checkout and order tracking – everything is handled through a clean, responsive interface that works on any device.
Perfect For
•	Grocery & Supermarkets – Multi-branch grocery stores, fresh produce shops, and daily essentials delivery.
•	Electronics & Gadgets – Computer shops, mobile stores, and consumer electronics retailers.
•	Fashion & Clothing – Apparel stores, shoe shops, and fashion boutiques.
•	Cosmetics & Beauty – Skincare, makeup, and beauty product stores.
•	Pharmacy & Health – Pharmacies, health supplement shops, and medical supply stores.
•	Books & Stationery – Bookshops, office supplies, and educational material stores.
•	Retail & General Stores – Multi-category retailers, wholesalers, and general merchandise shops.
•	F-Commerce & Online Shops – Facebook sellers and social media-based businesses moving to a professional storefront.
Add-on Product – Purchase Required
This is an add-on item and cannot run independently. You must first purchase the main 

The main product provides the Laravel backend API & Admin Panel that this storefront depends on. Without it, this application will not function.
Live Demo
Storefront: https://mrstore.devsteed.com
User: 01711111111
Password: 12345678
Key Features
CMS-Driven Homepage
•	20+ Pre-Built Section Templates – Product sliders, deal sliders, category showcases, banner layouts, and product galleries – all configurable from the admin panel.
•	Flexible Banner Layouts – Full-width single banner, two-banner split, three-banner grid, four-banner equal, five-banner quad layouts, and more.
•	Custom Background – Set background images or colors for each homepage section independently.
•	Drag & Sort Sections – Reorder homepage sections with sort order – no code changes needed.
•	Deal Countdown Timers – Display time-limited promotions with start/end dates on deal sections.
Product Catalog & Filtering
•	Category Browsing – Hierarchical category tree with sub-categories for organized product navigation.
•	Advanced Filters – Filter products by category, price range, variants (size, color, etc.), material, weight, and more.
•	Product Search – Real-time product search across the entire catalog.
•	Product Variants – Full variant support with individual pricing, images, and stock per variant combination.
•	“You May Also Like” – Related product recommendations on every product detail page.
Product Detail Page
•	Image Gallery – Multi-image viewer with zoom capability.
•	Variant Selection – Interactive variant picker (size, color, etc.) with dynamic price updates.
•	Stock Visibility – Real-time stock status display (in stock / out of stock).
•	Minimum Order Quantity – Enforced minimum order quantities per product.
•	Tax & VAT Display – Automatic tax calculation shown on product pages.
Product Reviews & Ratings
•	Star Ratings – 5-star rating system with visual distribution chart.
•	Customer Reviews – Authenticated customers can submit reviews with ratings and comments.
•	Rating Summary – Average rating and total review count displayed on product pages.
Cart & Checkout
•	Add to Cart – Add products with selected variants and quantity directly from product cards or detail pages.
•	Guest Cart – Cart stored in localStorage for guest users – no login required to browse and add items.
•	Guest Checkout – Allow customers to place orders without creating an account (configurable).
•	Order Summary – Itemized breakdown with subtotal, discounts, VAT, shipping charges, and payable total.
•	Shipping Zones – Delivery charge calculated automatically based on selected city/zone.
•	Shipping Address Form – Full shipping details: name, address, state, zip/postal code, phone.
Payments
•	Multiple Payment Gateways – Supports Stripe, PayPal, Razorpay, Paystack, and Cash on Delivery.
•	Dynamic Payment Methods – Payment options fetched from the backend – add or remove gateways from the admin panel without touching frontend code.
•	Secure Redirect Flow – Payment gateway redirect with order reference tracking.
Third-Party Payment Gateways – External Services Notice
The following payment gateways integrated into this product are independent third-party services and are not included in this product purchase. You must register for each service separately and agree to their own terms, conditions, and fee structures:
•	Stripe – Requires a separate Stripe account. Transaction fees apply. See stripe.com/pricing.
•	PayPal – Requires a separate PayPal Business account. Fees are charged per transaction. See paypal.com/fees.
•	Razorpay – Requires a separate Razorpay account. Transaction fees apply. See razorpay.com/pricing.
•	Paystack – Requires a separate Paystack account. Fees are charged per transaction. See paystack.com/pricing.
The author of this product has no control over and is not responsible for any fees, charges, or policy changes imposed by these third-party providers.
Orders & Order Tracking
•	Order History – Customers can view all past and current orders from their dashboard.
•	Order Details – Full invoice view with item breakdown, payment info, shipping details, and order status.
•	Order Status Tracking – Real-time order state updates (Pending, Confirmed, Shipped, Delivered, Cancelled).
Authentication
•	Email Registration & Login – Standard email/password authentication with Sanctum tokens.
•	Social Login – One-click login with Google, Facebook, and Twitter (configurable from admin).
•	User Profile – Customers can update their name, email, phone, profile picture, and password.
Social Login Providers – External Services Notice
Social login via Google, Facebook, and Twitter/X is powered by third-party OAuth providers. To enable social login on your store, you must independently register a developer account with each provider and obtain the required API credentials:
•	Google – Create a Google Cloud project and obtain OAuth 2.0 credentials at console.cloud.google.com.
•	Facebook – Register a Facebook Developer app and obtain App ID & Secret at developers.facebook.com.
•	Twitter/X – Create a Twitter Developer app and obtain API keys at developer.twitter.com.
These platforms are free to register, but usage may be subject to each provider’s own policies, rate limits, and potential fees. The author of this product has no control over changes to these external platforms.
Multi-Branch Support
•	Branch Selection – Customers choose their preferred branch for location-specific products and pricing.
•	Branch-Specific Catalog – Products, stock, and pricing can vary by branch.
•	Google Maps Integration – Display branch locations on an interactive map.
CMS Pages & Navigation
•	Custom Pages – About Us, Privacy Policy, Terms of Service, FAQ – all managed from admin panel.
•	Item Collection Pages – Create curated product pages (e.g., “Summer Sale”, “Daily Needs”) with selected products.
•	Top Menu Manager – Configure navigation menu items with internal or external links, ordering, and visibility.
•	Mega Menu – Category-based mega menu with sub-categories for quick navigation.
Theming & Branding
•	Dynamic Theme Colors – Primary color, secondary color, menu background, and font colors – all set from admin panel.
•	Custom Logo & Favicon – Upload standard and square logos plus browser favicon.
•	Social Media Links – Facebook, Instagram, YouTube, X (Twitter), Telegram, LinkedIn.
SEO & Digital Marketing
•	SEO Settings – Global meta title, description, keywords, and OG image – configurable from admin panel.
•	Meta Pixel (Facebook) – Built-in Facebook Pixel integration for conversion tracking.
•	Google Tag Manager – GTM container support for analytics and marketing tags.
Technology Stack
•	Framework: Next.js (App Router)
•	Language: TypeScript
•	UI: React with Server & Client Components
•	Styling: CSS Modules
•	API: REST API (connects to Laravel backend)
•	Auth: Laravel Sanctum token-based authentication
•	Node.js: 18.x or higher
•	Deployment: Vercel, Shared Hosting (cPanel), or any Node.js host

<p align="center">
  <img src="assets/hero.svg" width="100%" alt="Kisan Bazaar: From farm to market. Fair prices. Stronger farmers."/>
</p>
<p align="center">
  <img src="assets/crops.svg" width="100%" alt="Crops on the marketplace"/>
</p>
<p align="center">
  <strong>An AI-powered agricultural marketplace connecting farmers directly with buyers<br/>through transparent pricing, intelligent negotiation, and trusted trade.</strong>
</p>
<p align="center">
  <img src="https://img.shields.io/badge/Next.js-16-000000?style=for-the-badge&logo=nextdotjs&logoColor=white" alt="Next.js 16"/>
  <img src="https://img.shields.io/badge/React-19-61DAFB?style=for-the-badge&logo=react&logoColor=black" alt="React 19"/>
  <img src="https://img.shields.io/badge/Tailwind_CSS-3-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white" alt="Tailwind CSS 3"/>
  <img src="https://img.shields.io/badge/AI-Google_Gemini-4285F4?style=for-the-badge&logo=google&logoColor=white" alt="Google Gemini"/>
  <img src="https://img.shields.io/badge/License-MIT-22C55E?style=for-the-badge" alt="MIT License"/>
</p>
<p align="center">
  <a href="#-the-vision">Vision</a> •
  <a href="#-features">Features</a> •
  <a href="#-how-it-works">How It Works</a> •
  <a href="#-architecture">Architecture</a> •
  <a href="#-quick-start">Quick Start</a> •
  <a href="#-roadmap">Roadmap</a> •
  <a href="#-contributing">Contributing</a>
</p>
<img src="assets/divider.svg" width="100%" alt=""/>
🌱 The Vision
Agriculture feeds the world. Farmers deserve a better marketplace.
Traditional agricultural markets often involve multiple intermediaries, limited price transparency, and communication barriers. Kisan Bazaar is a digital marketplace where farmers showcase produce, buyers discover quality crops, and both sides negotiate directly with AI assistance.
> ### 🌾 Grow More. Earn Fairer. Trade Smarter.
Challenge	Our Approach
Limited market access	Direct digital marketplace
Price uncertainty	Transparent crop listings
Communication barriers	AI-assisted negotiation
Lack of transaction visibility	Order tracking
Trust concerns	Ratings and reviews
<img src="assets/divider.svg" width="100%" alt=""/>
✨ Features
<table>
<tr>
<td width="50%" valign="top">
🛒 Crop Marketplace
List and explore produce with descriptions, quality grades, harvest dates, locations, and certifications.
</td>
<td width="50%" valign="top">
🤖 AI Negotiation
Google Gemini offers price suggestions, counter-offer insights, and assisted conversations.
</td>
</tr>
<tr>
<td valign="top">
🔐 Authentication
JWT sessions, bcrypt password hashing, Farmer and Buyer profiles, and profile switching.
</td>
<td valign="top">
🚚 Order Tracking
Follow orders from confirmation through dispatch and delivery, with full history.
</td>
</tr>
<tr>
<td valign="top">
💳 Payment Experience
A simulated escrow-style checkout with payment summary and confirmation. No real money moves.
</td>
<td valign="top">
⭐ Ratings & Reviews
Buyer and seller feedback and product ratings that build community trust.
</td>
</tr>
<tr>
<td valign="top">
🌓 Adaptive Theme
Dark and light modes with theme persistence.
</td>
<td valign="top">
📱 Responsive Design
Layouts for mobile, tablet, and desktop with accessible UI components.
</td>
</tr>
</table>
<img src="assets/divider.svg" width="100%" alt=""/>
🌿 How It Works
<p align="center">
  <img src="assets/journey.svg" width="100%" alt="Join, Discover, Negotiate, Purchase, Track, Review"/>
</p>
Step	Stage	What happens
1	👨‍🌾 Join	Register as a Farmer or Buyer
2	🌾 Discover	Browse produce and listings
3	💬 Negotiate	Chat and explore price suggestions
4	🛍️ Purchase	Order through the checkout
5	🚚 Track	Follow progress and delivery
6	⭐ Review	Share feedback and build trust
🧠 A negotiation, step by step
<p align="center">
  <img src="assets/chat.svg" width="100%" alt="Illustrative negotiation chat"/>
</p>
```mermaid
sequenceDiagram
    actor B as 🛍️ Buyer
    participant K as 🌾 Kisan Bazaar
    participant G as 🤖 Gemini
    actor F as 👨‍🌾 Farmer
    B->>K: Make an offer
    K->>G: Share negotiation context
    G-->>K: Suggest price and counter-offer
    K-->>B: Show insight
    B->>F: Negotiate directly
    F-->>B: Accept or counter
```
> [!NOTE]
> AI suggestions are informational and are not guaranteed market prices.
<!--
📸 SCREENSHOTS: add the four images to public/screenshots/, then delete this comment's opening and closing lines.

## 📸 Preview

<p align="center">
  <img src="public/screenshots/home.png" width="48%" alt="Homepage"/>
  <img src="public/screenshots/marketplace.png" width="48%" alt="Marketplace"/>
  <img src="public/screenshots/negotiation.png" width="48%" alt="AI negotiation"/>
  <img src="public/screenshots/orders.png" width="48%" alt="Order tracking"/>
</p>
<img src="assets/divider.svg" width="100%" alt=""/>
🏗️ Architecture
<p align="center">
  <img src="https://skillicons.dev/icons?i=nextjs,react,js,tailwind,nodejs,sqlite,git,github,vscode" alt="Tech stack icons"/>
</p>
```mermaid
flowchart LR
    U["👤 Farmer / Buyer"] --> UI["⚛️ Next.js + React UI"]
    UI <--> IDB[("💾 IndexedDB via Dexie")]
    UI --> API["⚙️ API Routes"]
    API --> AUTH["🔐 JWT + bcrypt"]
    API <--> DB[("🗄️ SQLite")]
    API --> AI["🤖 Google Gemini"]
```
Technology	Purpose
Next.js 16	Full-stack web application
React 19	Interactive user interface
Tailwind CSS 3	Responsive styling
Lucide React	Icons
Google Gemini API	Negotiation assistant
Dexie.js	Client-side IndexedDB
SQLite3	Server-side storage
JWT + Bcrypt.js	Sessions and password hashing
Canvas Confetti	UI feedback
<details>
<summary><b>📁 Project structure</b></summary>
```text
KISAN-BAZAAR/
├── app/
│   ├── api/
│   │   ├── auth/
│   │   └── ...
│   ├── globals.css
│   ├── layout.js
│   └── page.js
├── src/
│   ├── components/
│   │   ├── AddCropListing.jsx
│   │   ├── AdditionalFeaturesSection.jsx
│   │   ├── AuthModal.jsx
│   │   ├── DirectNegotiationChat.jsx
│   │   ├── ListingCatalog.jsx
│   │   ├── Navbar.jsx
│   │   ├── OrderTracking.jsx
│   │   ├── PaymentCheckoutModal.jsx
│   │   ├── PlaceOrderSummary.jsx
│   │   └── RateReviewModal.jsx
│   └── db/
├── assets/
├── public/
├── package.json
└── README.md
```
</details>
<img src="assets/divider.svg" width="100%" alt=""/>
🚀 Quick Start
You need: Node.js (a version your Next.js release supports; Next.js 16 requires 20.9 or later), a package manager, and a Google Gemini API key.
```bash
git clone https://github.com/YOUR_USERNAME/kissan-bazar.git
cd kissan-bazar
npm install
```
Create `.env.local` in the project root:
```env
GEMINI_API_KEY=your_google_gemini_api_key
JWT_SECRET=your_secure_jwt_secret
```
> [!WARNING]
> Never commit `.env.local` or expose secret keys in frontend code.
```bash
npm run dev
```
Open http://localhost:3000 🎉
Command	Description
`npm run dev`	Start development server
`npm run build`	Create production build
`npm run start`	Run production server
`npm run lint`	Run code quality checks
<img src="assets/divider.svg" width="100%" alt=""/>
🔮 Roadmap
[ ] Live agricultural market price integration
[ ] Multilingual support for regional farmers
[ ] Advanced AI crop price recommendations
[ ] Weather-based agricultural insights
[ ] Real payment gateway
[ ] Verified farmer and buyer profiles
[ ] Analytics dashboard
[ ] Real-time delivery and logistics integration
[ ] Mobile application
🤝 Contributing
Ideas, bug reports, and feature requests are welcome.
Fork the repository
Create a branch: `git checkout -b feature/AmazingFeature`
Commit: `git commit -m "Add AmazingFeature"`
Push: `git push origin feature/AmazingFeature`
Open a Pull Request
📄 License
Distributed under the MIT License. See the `LICENSE` file for details.
<img src="assets/divider.svg" width="100%" alt=""/>
<p align="center">
  <img src="assets/footer.svg" width="100%" alt="Growing a smarter agricultural future"/>
</p>
<p align="center">
  <b>🌾 Built with ❤️ for farmers, buyers, and a better agricultural ecosystem.</b><br/>
  <sub>© 2026 Kisan Bazaar</sub>
</p>

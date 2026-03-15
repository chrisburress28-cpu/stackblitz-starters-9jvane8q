This is a [Next.js](https://nextjs.org/) project bootstrapped with [`create-next-app`](https://github.com/vercel/next.js/tree/canary/packages/create-next-app).

## Getting Started

First, run the development server:

```bash
npm run dev
# or
yarn dev
# or
pnpm dev
# or
bun run dev
```

Open [http://localhost:3000](http://localhost:3000) with your browser to see the result.

You can start editing the page by modifying `app/page.tsx`. The page auto-updates as you edit the file.

This project uses [`next/font`](https://nextjs.org/docs/basic-features/font-optimization) to automatically optimize and load Inter, a custom Google Font.

## Learn More

To learn more about Next.js, take a look at the following resources:

- [Next.js Documentation](https://nextjs.org/docs) - learn about Next.js features and API.
- [Learn Next.js](https://nextjs.org/learn) - an interactive Next.js tutorial.

You can check out [the Next.js GitHub repository](https://github.com/vercel/next.js/) - your feedback and contributions are welcome!

## Deploy on Vercel

The easiest way to deploy your Next.js app is to use the [Vercel Platform](https://vercel.com/new?utm_medium=default-template&filter=next.js&utm_source=create-next-app&utm_campaign=create-next-app-readme) from the creators of Next.js.

Check out our [Next.js deployment documentation](https://nextjs.org/docs/deployment) for more details.
npx create-next-app@latest big-whale-flip
cd big-whale-flip
npm install
npm install tailwindcss postcss autoprefixer stripe openai
npx tailwindcss init -pbig-whale-flip-platform
│
app
│
├ page.jsx
├ layout.jsx
│
├ dashboard/page.jsx
├ deals/page.jsx
├ marketplace/page.jsx
├ login/page.jsx
├ register/page.jsx
│
├ api
│   ├ auth/login/route.js
│   ├ auth/register/route.js
│   ├ ai/analyze/route.js
│   ├ deals/route.js
│   └ payments/stripe/route.js
│
components
│
├ Navbar.jsx
├ Sidebar.jsx
├ DealCard.jsx
├ FlipCalculator.jsx
├ DealFinder.jsx
├ MarketplaceCard.jsx
│
lib
│
├ db.js
├ ai.js
├ stripe.js
│
models
│
├ User.js
├ Deal.js
├ Property.js
│
styles
│
globals.cssbig-whale-flip
│
app
│
├ page.jsx
├ dashboard/page.jsx
├ deals/page.jsx
├ marketplace/page.jsx
│
├ api
│  ├ ai/analyze/route.js
│  ├ auth/login/route.js
│  └ stripe/route.js
│
components
│
├ Navbar.jsx
├ FlipCalculator.jsx
├ DealCard.jsx
│
lib
│
├ ai.js
├ stripe.jsimport Navbar from "../components/Navbar"

export default function Home(){

return(

<div>

<Navbar/>

<div className="p-20 text-center">

<h1 className="text-5xl font-bold">
🐋 Big Whale Flip
</h1>

<p className="mt-4 text-xl">
AI Powered House Flipping Platform
</p>

<a
href="/dashboard"
className="bg-blue-500 px-6 py-3 rounded mt-6 inline-block"
>

Launch Dashboard

</a>

</div>

</div>

)

}import FlipCalculator from "../../components/FlipCalculator"
import DealCard from "../../components/DealCard"

export default function Dashboard(){

return(

<div className="p-10">

<h1 className="text-3xl font-bold mb-6">
Investor Dashboard
</h1>

<div className="grid grid-cols-3 gap-6">

<DealCard/>

<FlipCalculator/>

<div className="bg-slate-800 p-6 rounded">

<h2>Marketplace Deal</h2>

<p>456 Oak St</p>
<p>Profit $65k</p>

<button className="bg-purple-500 px-4 py-2 rounded mt-2">
Reserve
</button>

</div>

</div>

</div>

)

}"use client"

import { useState } from "react"

export default function FlipCalculator(){

const [profit,setProfit] = useState(0)

function calculate(){

let purchase = 115000
let repair = 35000
let arv = 235000

setProfit(arv - purchase - repair)

}

return(

<div className="bg-slate-800 p-6 rounded">

<h2 className="text-xl mb-3">Flip Calculator</h2>

<button
onClick={calculate}
className="bg-green-500 px-4 py-2 rounded"
>

Calculate Profit

</button>

<p className="mt-4">Profit: ${profit}</p>

</div>

)

}export default function DealCard(){

return(

<div className="bg-slate-800 p-6 rounded">

<h2 className="text-xl mb-3">
🔥 Hot Deal
</h2>

<p>421 Pine St</p>

<p>Purchase $115k</p>
<p>Repair $35k</p>
<p>ARV $235k</p>

<p className="mt-2 font-bold">
Profit $85k
</p>

<button className="bg-blue-500 px-4 py-2 rounded mt-3">

Analyze Deal

</button>

</div>

)

}export default function Navbar(){

return(

<div className="flex justify-between p-4 bg-slate-900">

<h1>🐋 Big Whale Flip</h1>

<div className="flex gap-6">

<a href="/">Home</a>
<a href="/dashboard">Dashboard</a>
<a href="/deals">Deals</a>
<a href="/marketplace">Marketplace</a>

</div>

</div>

)

}export async function POST(req){

const body = await req.json()

const address = body.address

return Response.json({

flipScore:9.2,
arv:245000,
repair:42000,
profit:78000

})

}export async function POST(req){

const body = await req.json()

if(body.email && body.password){

return Response.json({status:"success"})

}

return Response.json({status:"failed"})

}import Stripe from "stripe"

export const stripe = new Stripe(process.env.STRIPE_KEY)npm run devhttp://localhost:3000big-whale-flip-platform
│
app
│
├ page.jsx
├ layout.jsx
│
├ dashboard/page.jsx
├ deals/page.jsx
├ marketplace/page.jsx
├ login/page.jsx
├ register/page.jsx
│
├ api
│   ├ auth/login/route.js
│   ├ auth/register/route.js
│   ├ ai/analyze/route.js
│   ├ deals/route.js
│   └ payments/stripe/route.js
│
components
│
├ Navbar.jsx
├ Sidebar.jsx
├ DealCard.jsx
├ FlipCalculator.jsx
├ DealFinder.jsx
├ MarketplaceCard.jsx
│
lib
│
├ db.js
├ ai.js
├ stripe.js
│
models
│
├ User.js
├ Deal.js
├ Property.js
│
styles
│
globals.cssimport mongoose from "mongoose"

const MONGO = process.env.MONGO_URI

export async function connectDB(){

if(mongoose.connection.readyState === 1){
return
}

await mongoose.connect(MONGO)

}import mongoose from "mongoose"

const UserSchema = new mongoose.Schema({

email:String,
password:String,
plan:{
type:String,
default:"free"
},

})

export default mongoose.models.User ||
mongoose.model("User",UserSchema)import mongoose from "mongoose"

const DealSchema = new mongoose.Schema({

address:String,
purchase:Number,
repair:Number,
arv:Number,
profit:Number,

})

export default mongoose.models.Deal ||
mongoose.model("Deal",DealSchema)export function analyzeDeal(purchase,repair,arv){

const profit = arv - purchase - repair

let score = 0

if(profit > 50000) score = 9
else if(profit > 30000) score = 7
else score = 5

return {

profit,
flipScore:score

}

}import { analyzeDeal } from "@/lib/ai"

export async function POST(req){

const body = await req.json()

const result = analyzeDeal(

body.purchase,
body.repair,
body.arv

)

return Response.json(result)

}"use client"

import { useState } from "react"

export default function FlipCalculator(){

const [purchase,setPurchase] = useState(0)
const [repair,setRepair] = useState(0)
const [arv,setArv] = useState(0)
const [profit,setProfit] = useState(0)

async function calculate(){

const res = await fetch("/api/ai/analyze",{

method:"POST",
body:JSON.stringify({

purchase,
repair,
arv

})

})

const data = await res.json()

setProfit(data.profit)

}

return(

<div>

<h2>Flip Calculator</h2>

<input placeholder="Purchase"
onChange={(e)=>setPurchase(e.target.value)}/>

<input placeholder="Repair"
onChange={(e)=>setRepair(e.target.value)}/>

<input placeholder="ARV"
onChange={(e)=>setArv(e.target.value)}/>

<button onClick={calculate}>
Analyze
</button>

<p>Profit: ${profit}</p>

</div>

)

}export default function DealCard({deal}){

return(

<div className="deal">

<h3>{deal.address}</h3>

<p>Purchase ${deal.purchase}</p>
<p>Repair ${deal.repair}</p>
<p>ARV ${deal.arv}</p>

<p>Profit ${deal.profit}</p>

<button>
Analyze Deal
</button>

</div>

)

}import FlipCalculator from "@/components/FlipCalculator"

export default function Dashboard(){

return(

<div>

<h1>Big Whale Flip Dashboard</h1>

<FlipCalculator/>

</div>

)

}import DealCard from "@/components/DealCard"

export default function Deals(){

const deals=[

{

address:"421 Pine St",
purchase:115000,
repair:35000,
arv:235000,
profit:85000

}

]

return(

<div>

<h1>AI Deal Finder</h1>

{deals.map(d=>(

<DealCard deal={d}/>

))}

</div>

)

}import Stripe from "stripe"

export const stripe = new Stripe(
process.env.STRIPE_SECRET
)export async function POST(req){

const body = await req.json()

if(body.email && body.password){

return Response.json({
status:"success"
})

}

return Response.json({
status:"failed"
})

}export default function Home(){

return(

<div>

<h1>Big Whale Flip</h1>

<p>
AI Powered House Flipping Platform
</p>

<a href="/dashboard">
Enter Dashboard
</a>

</div>

)

}npm install mongoose stripe
npm run dev
http://localhost:3000
1. Landing Website
2. Investor Dashboard
3. AI Deal Finder (Class One AI)
4. Flip Calculator
5. Investor Marketplace
6. Admin Panel
7. Mobile App
8. Payments & Subscription
9. Data & Analytics
10. Security & Automation
User Request → Frontend → Backend API → AI Engine → DB / External Data → Response
┌─────────────┐
          │ Landing Web │
          └─────┬───────┘
                │
          ┌─────▼───────┐
          │ Frontend     │ (Next.js / React / Tailwind)
          └─────┬───────┘
                │ API Requests
          ┌─────▼───────┐
          │ Backend API  │ (Node.js / Express)
          └─────┬───────┘
                │
  ┌─────────────┼─────────────┐
  │             │             │
┌─▼─┐       ┌───▼───┐     ┌───▼───┐
│DB │       │AI Engine│    │Stripe │
└───┘       └────────┘    └───────┘
  │             │             │
  └───────┬─────┴───────┬─────┘
          │             │
      Analytics     Admin Panel
          │             │
      Investor Dashboard / Mobile App
      MONGO_URI=
STRIPE_SECRET=
OPENAI_API_KEY=big-whale-flip/
│
├─ app/
│   ├─ page.jsx                # Landing page
│   ├─ layout.jsx              # Global layout with Navbar
│   ├─ dashboard/page.jsx      # Investor dashboard
│   ├─ deals/page.jsx          # AI Deal Finder
│   ├─ marketplace/page.jsx    # Marketplace
│   ├─ login/page.jsx          # Login page
│   ├─ register/page.jsx       # Register page
│
├─ api/
│   ├─ auth/login/route.js
│   ├─ auth/register/route.js
│   ├─ ai/analyze/route.js
│   ├─ deals/route.js
│   └─ payments/stripe/route.js
│
├─ components/
│   ├─ Navbar.jsx
│   ├─ Sidebar.jsx
│   ├─ DealCard.jsx
│   ├─ FlipCalculator.jsx
│   ├─ DealFinder.jsx
│   └─ MarketplaceCard.jsx
│
├─ lib/
│   ├─ db.js                  # MongoDB connection
│   ├─ ai.js                  # Class One AI engine
│   └─ stripe.js               # Stripe setup
│
├─ models/
│   ├─ User.js
│   ├─ Deal.js
│   └─ Property.js
│
├─ styles/
│   └─ globals.css
│
├─ .env.local                 # Environment variables
└─ package.jsonMONGO_URI=your_mongodb_uri
STRIPE_SECRET=your_stripe_secret
OPENAI_API_KEY=your_openai_api_key
NEXT_PUBLIC_BASE_URL=http://localhost:3000import mongoose from "mongoose";

const MONGO = process.env.MONGO_URI;

export async function connectDB() {
  if (mongoose.connection.readyState === 1) return;
  await mongoose.connect(MONGO);
  console.log("MongoDB connected");
}import mongoose from "mongoose";

const UserSchema = new mongoose.Schema({
  email: String,
  password: String,
  plan: { type: String, default: "free" },
});

export default mongoose.models.User || mongoose.model("User", UserSchema);import mongoose from "mongoose";

const DealSchema = new mongoose.Schema({
  address: String,
  purchase: Number,
  repair: Number,
  arv: Number,
  profit: Number,
});

export default mongoose.models.Deal || mongoose.model("Deal", DealSchema);export function analyzeDeal(purchase, repair, arv) {
  const profit = arv - purchase - repair;
  let flipScore = profit > 50000 ? 9 : profit > 30000 ? 7 : 5;

  return { profit, flipScore };
}"use client";
import { useState } from "react";

export default function FlipCalculator() {
  const [purchase, setPurchase] = useState(0);
  const [repair, setRepair] = useState(0);
  const [arv, setArv] = useState(0);
  const [profit, setProfit] = useState(0);

  async function calculate() {
    const res = await fetch("/api/ai/analyze", {
      method: "POST",
      body: JSON.stringify({ purchase, repair, arv }),
    });
    const data = await res.json();
    setProfit(data.profit);
  }

  return (
    <div className="bg-slate-800 p-6 rounded">
      <h2 className="text-xl mb-3">Flip Calculator</h2>
      <input placeholder="Purchase Price" onChange={e => setPurchase(Number(e.target.value))} className="mb-2 p-2 text-black w-full"/>
      <input placeholder="Repair Cost" onChange={e => setRepair(Number(e.target.value))} className="mb-2 p-2 text-black w-full"/>
      <input placeholder="ARV" onChange={e => setArv(Number(e.target.value))} className="mb-2 p-2 text-black w-full"/>
      <button onClick={calculate} className="bg-green-500 px-4 py-2 rounded mt-2">Analyze</button>
      <p className="mt-2 font-bold">Profit: ${profit}</p>
    </div>
  );
}export default function DealCard({ deal }) {
  return (
    <div className="bg-slate-800 p-6 rounded">
      <h3 className="text-lg font-semibold">{deal.address}</h3>
      <p>Purchase: ${deal.purchase}</p>
      <p>Repair: ${deal.repair}</p>
      <p>ARV: ${deal.arv}</p>
      <p className="font-bold">Profit: ${deal.profit}</p>
      <button className="mt-2 bg-blue-500 px-4 py-2 rounded">Analyze Deal</button>
    </div>
  );
}import FlipCalculator from "@/components/FlipCalculator";
import DealCard from "@/components/DealCard";

export default function Dashboard() {
  const deals = [
    { address: "421 Pine St", purchase: 115000, repair: 35000, arv: 235000, profit: 85000 },
  ];

  return (
    <div className="p-10">
      <h1 className="text-3xl font-bold mb-6">Investor Dashboard</h1>
      <div className="grid grid-cols-3 gap-6">
        <DealCard deal={deals[0]} />
        <FlipCalculator />
        <div className="bg-slate-800 p-6 rounded">
          <h2 className="text-xl mb-2">Marketplace Deal</h2>
          <p>456 Oak St</p>
          <p>Profit: $65k</p>
          <button className="bg-purple-500 px-4 py-2 rounded mt-2">Reserve</button>
        </div>
      </div>
    </div>
  );
}import { analyzeDeal } from "@/lib/ai";

export async function POST(req) {
  const body = await req.json();
  const result = analyzeDeal(body.purchase, body.repair, body.arv);
  return Response.json(result);
}export async function POST(req) {
  const body = await req.json();
  if (body.email && body.password) return Response.json({ status: "success" });
  return Response.json({ status: "failed" });
}export async function POST(req) {
  const body = await req.json();
  if (body.email && body.password) return Response.json({ status: "success" });
  return Response.json({ status: "failed" });
}import Stripe from "stripe";
export const stripe = new Stripe(process.env.STRIPE_SECRET);big-whale-flip/
│
├─ app/
│   ├─ page.jsx                # Landing page
│   ├─ layout.jsx              # Global layout
│   ├─ dashboard/page.jsx      # Investor dashboard
│   ├─ deals/page.jsx          # AI Deal Finder
│   ├─ marketplace/page.jsx    # Marketplace
│   ├─ login/page.jsx          # Login
│   ├─ register/page.jsx       # Register
│
├─ api/
│   ├─ auth/login/route.js
│   ├─ auth/register/route.js
│   ├─ ai/analyze/route.js
│   ├─ deals/route.js
│   └─ payments/stripe/route.js
│
├─ components/
│   ├─ Navbar.jsx
│   ├─ Sidebar.jsx
│   ├─ DealCard.jsx
│   ├─ FlipCalculator.jsx
│   ├─ DealFinder.jsx
│   └─ MarketplaceCard.jsx
│
├─ lib/
│   ├─ db.js                  # MongoDB connection
│   ├─ ai.js                  # Class One AI (real predictive models)
│   ├─ stripe.js               # Stripe integration
│   └─ propertyAPI.js          # MLS / Zillow / foreclosure data fetch
│
├─ models/
│   ├─ User.js
│   ├─ Deal.js
│   └─ Property.js
│
├─ mobile/
│   └─ App.jsx                # React Native mobile app
│
├─ styles/
│   └─ globals.css
│
├─ .env.local                 # Env variables
└─ package.jsonMONGO_URI=your_mongodb_uri
STRIPE_SECRET=your_stripe_secret
OPENAI_API_KEY=your_openai_api_key
MLS_API_KEY=your_mls_api_key
NEXT_PUBLIC_BASE_URL=https://yourdomain.comimport mongoose from "mongoose";

const MONGO = process.env.MONGO_URI;

export async function connectDB() {
  if (mongoose.connection.readyState === 1) return;
  await mongoose.connect(MONGO);
  console.log("MongoDB connected");
}import OpenAI from "openai";
const openai = new OpenAI({ apiKey: process.env.OPENAI_API_KEY });

export async function analyzeDeal({ address, purchase, repair, arv }) {
  const profit = arv - purchase - repair;
  let flipScore = profit > 50000 ? 9 : profit > 30000 ? 7 : 5;

  // AI enhancement: Use OpenAI to predict market trends & neighborhood growth
  const aiAnalysis = await openai.chat.completions.create({
    model: "gpt-4",
    messages: [
      {
        role: "system",
        content: "Analyze a property investment deal and return risk & ROI insights."
      },
      {
        role: "user",
        content: `Address: ${address}, Purchase: ${purchase}, Repair: ${repair}, ARV: ${arv}`
      }
    ],
  });

  return {
    profit,
    flipScore,
    aiSummary: aiAnalysis.choices[0].message.content
  };
}export async function fetchProperties(city) {
  const response = await fetch(`https://api.mls.com/properties?city=${city}&key=${process.env.MLS_API_KEY}`);
  const data = await response.json();
  return data.properties;
}"use client";
import { useState } from "react";

export default function FlipCalculator() {
  const [purchase, setPurchase] = useState(0);
  const [repair, setRepair] = useState(0);
  const [arv, setArv] = useState(0);
  const [profit, setProfit] = useState(0);

  async function calculate() {
    const res = await fetch("/api/ai/analyze", {
      method: "POST",
      body: JSON.stringify({ purchase, repair, arv, address: "User Input Address" }),
    });
    const data = await res.json();
    setProfit(data.profit);
  }

  return (
    <div className="bg-slate-800 p-6 rounded">
      <h2 className="text-xl mb-3">Flip Calculator</h2>
      <input placeholder="Purchase Price" onChange={e => setPurchase(Number(e.target.value))} className="mb-2 p-2 text-black w-full"/>
      <input placeholder="Repair Cost" onChange={e => setRepair(Number(e.target.value))} className="mb-2 p-2 text-black w-full"/>
      <input placeholder="ARV" onChange={e => setArv(Number(e.target.value))} className="mb-2 p-2 text-black w-full"/>
      <button onClick={calculate} className="bg-green-500 px-4 py-2 rounded mt-2">Analyze</button>
      <p className="mt-2 font-bold">Profit: ${profit}</p>
    </div>
  );
}import Stripe from "stripe";
export const stripe = new Stripe(process.env.STRIPE_SECRET);

export async function createSubscription(customerId, priceId) {
  return await stripe.subscriptions.create({
    customer: customerId,
    items: [{ price: priceId }],
    payment_behavior: "default_incomplete",
    expand: ["latest_invoice.payment_intent"]
  });
}import React from "react";
import { View, Text, Button } from "react-native";
import FlipCalculator from "../components/FlipCalculator";

export default function App() {
  return (
    <View style={{ flex: 1, padding: 20 }}>
      <Text style={{ fontSize: 24, fontWeight: "bold", marginBottom: 20 }}>Big Whale Flip Mobile</Text>
      <FlipCalculator />
      <Button title="Go to Deals" onPress={() => {}} />
    </View>
  );
}npm install next react react-dom tailwindcss postcss autoprefixer mongoose stripe openai react-native
npx tailwindcss init -p@tailwind base;
@tailwind components;
@tailwind utilities;

body{
background:#0f172a;
color:white;
}app/dashboard/page.jsxexport default function Dashboard() {
  return (
    <div className="min-h-screen p-10">

      <h1 className="text-4xl font-bold mb-6">
        🐋 Big Whale Flip Dashboard
      </h1>

      <div className="grid grid-cols-3 gap-6">

        <div className="bg-slate-800 p-6 rounded-xl">
          <h2 className="text-xl font-semibold mb-3">Hot Auto Deals</h2>

          <p>421 Pine St</p>
          <p>Purchase: $115k</p>
          <p>Repair: $35k</p>
          <p>ARV: $235k</p>

          <button className="mt-3 bg-blue-500 px-4 py-2 rounded">
            Analyze Deal
          </button>
        </div>

        <div className="bg-slate-800 p-6 rounded-xl">
          <h2 className="text-xl font-semibold mb-3">Flip Calculator</h2>

          <input className="w-full mb-2 p-2 text-black"
          placeholder="Purchase Price"/>

          <input className="w-full mb-2 p-2 text-black"
          placeholder="Repair Cost"/>

          <input className="w-full mb-2 p-2 text-black"
          placeholder="ARV"/>

          <button className="bg-green-500 px-4 py-2 rounded">
            Calculate Profit
          </button>
        </div>

        <div className="bg-slate-800 p-6 rounded-xl">
          <h2 className="text-xl font-semibold mb-3">
            Investor Marketplace
          </h2>

          <p>456 Oak St</p>
          <p>Wholesale: $95k</p>
          <p>Profit: $65k</p>

          <button className="mt-3 bg-purple-500 px-4 py-2 rounded">
            Reserve Deal
          </button>
        </div>

      </div>
    </div>
  )
}/** @type {import('tailwindcss').Config} */
module.exports = {
  content: [
    "./app/**/*.{js,ts,jsx,tsx}",
    "./components/**/*.{js,ts,jsx,tsx}"
  ],
  theme: {
    extend: {},
  },
  plugins: [],
}npx create-next-app@latest big-whale-flip
cd big-whale-flip
npm install
npm install tailwindcss postcss autoprefixer
npx tailwindcss init -pBig Whale Flip
Big Whale Credit
Big Whale Builder
Big Whale Invest
Deal listing fee $25
WholesaleBasic $29/month
Pro $79/month
Elite $199/monthr plan $79/month
JWT login authentication
Encrypted passwords
API rate limiting
Bot detection
Fraud monitoring
HTTPS encryption 
Today's Deals Found
ROI Calculator
Flip Score Analyzer
Investor Network
Projected Profit
ROI
Flip Score

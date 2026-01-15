import React, { useState, useEffect, useRef } from 'react';
import { 
  ShoppingBag, 
  ShoppingBasket, 
  User, 
  Search, 
  Star, 
  Heart, 
  ChevronRight, 
  ChevronLeft, 
  Plus, 
  Minus,
  Trash2, 
  MapPin, 
  Scissors, 
  Home, 
  CheckCircle,
  Truck,
  LogOut,
  CreditCard,
  Settings,
  Bell,
  Package,
  Wallet,
  Banknote,
  ArrowRight,
  Shield,
  Stethoscope, 
  Dog, 
  Sparkles, 
  Calendar,
  Gift,
  Lock,
  Mail,
  HelpCircle,
  FileText,
  MessageSquare,
  X,
  Clock,
  AlertCircle,
  Leaf,
  Share2,
  Info,
  Phone,
  Edit2
} from 'lucide-react';
import { initializeApp } from 'firebase/app';
import { getAuth, signInAnonymously, onAuthStateChanged, signInWithCustomToken } from 'firebase/auth';
import { getFirestore, collection, addDoc, query, orderBy, onSnapshot, serverTimestamp, getDocs } from 'firebase/firestore';

// --- Firebase Config (Placeholder) ---
const firebaseConfig = typeof __firebase_config !== 'undefined' ? JSON.parse(__firebase_config) : {
  apiKey: "PLACEHOLDER",
  authDomain: "pawzy-placeholder.firebaseapp.com",
  projectId: "pawzy-placeholder",
  storageBucket: "pawzy-placeholder.firebasestorage.app",
  messagingSenderId: "123456789",
  appId: "1:123456789:web:abcdef"
};

const app = initializeApp(firebaseConfig);
const auth = getAuth(app);
const db = getFirestore(app);
const appId = typeof __app_id !== 'undefined' ? __app_id : 'pawzy-default';

// --- Constants ---
const VAT_RATE = 0.10; // 10% Bahrain VAT
const CURRENCY = "BHD";

// --- Translations ---
const translations = {
  en: {
    welcome: "Welcome to Pawzy",
    shopByPet: "Shop by Pet",
    featured: "New Arrivals",
    recommended: "Recommended For You",
    addToCart: "Add to Bag",
    buyNow: "Buy Now",
    desc: "Description",
    ingredients: "Ingredients",
    brand: "Brand Info",
    profile: "My Account",
    loginGoogle: "Sign in with Google",
    logout: "Log Out",
    nav: { home: "Home", shop: "Shop", services: "Services", cart: "Bag", account: "Account" },
    cart: { 
      title: "My Bag", 
      empty: "Your bag is empty", 
      checkout: "Proceed to Checkout", 
      total: "Order Total", 
      subtotal: "Items", 
      vat: "VAT (10%)", 
      delivery: "Delivery & Handling",
      payment: "Select Payment Method"
    },
    checkout: {
      title: "Checkout",
      step1: "Shipping",
      step2: "Payment",
      placeOrder: "Place Order",
      success: "Order Placed Successfully!"
    },
    services: { title: "Pet Care Services", book: "Book Appointment" },
    account: {
      orders: "Your Orders",
      addresses: "Saved Addresses",
      wishlist: "My Wishlist",
      wallet: "My Wallet",
      privacy: "Privacy Policy",
      help: "Help & Feedback",
      settings: "Settings",
      notifications: "Notifications",
      editProfile: "Edit Profile"
    },
    auth: {
      loginTitle: "Welcome Back",
      signupTitle: "Create Account",
      email: "Email Address",
      pass: "Password",
      name: "Full Name",
      loginBtn: "Sign In",
      signupBtn: "Sign Up",
      switchLogin: "Already have an account? Sign In",
      switchSignup: "Don't have an account? Sign Up"
    }
  },
  ar: {
    welcome: "مرحبًا بكم في بوزي",
    shopByPet: "تسوق حسب الحيوان",
    featured: "وصل حديثاً",
    recommended: "موصى به لك",
    addToCart: "أضف إلى الحقيبة",
    buyNow: "شراء الآن",
    desc: "وصف المنتج",
    ingredients: "المكونات",
    brand: "العلامة التجارية",
    profile: "حسابي",
    loginGoogle: "تسجيل الدخول عبر جوجل",
    logout: "تسجيل خروج",
    nav: { home: "الرئيسية", shop: "تسوق", services: "خدمات", cart: "الحقيبة", account: "حسابي" },
    cart: { 
      title: "حقيبة التسوق", 
      empty: "الحقيبة فارغة", 
      checkout: "متابعة الشراء", 
      total: "إجمالي الطلب", 
      subtotal: "العناصر", 
      vat: "ضريبة (10%)", 
      delivery: "الشحن والمناولة",
      payment: "اختر طريقة الدفع"
    },
    checkout: {
      title: "الدفع",
      step1: "الشحن",
      step2: "الدفع",
      placeOrder: "إتمام الطلب",
      success: "تم الطلب بنجاح!"
    },
    services: { title: "خدمات العناية بالحيوانات", book: "حجز موعد" },
    account: {
      orders: "طلباتك",
      addresses: "عناوينك",
      wishlist: "قائمة الرغبات",
      wallet: "محفظتي",
      privacy: "سياسة الخصوصية",
      help: "المساعدة والتعليقات",
      settings: "الإعدادات",
      notifications: "إشعارات",
      editProfile: "تعديل الملف الشخصي"
    },
    auth: {
      loginTitle: "مرحبًا بعودتك",
      signupTitle: "إنشاء حساب",
      email: "البريد الإلكتروني",
      pass: "كلمة المرور",
      name: "الاسم الكامل",
      loginBtn: "تسجيل الدخول",
      signupBtn: "إنشاء حساب",
      switchLogin: "لديك حساب بالفعل؟ تسجيل الدخول",
      switchSignup: "ليس لديك حساب؟ إنشاء حساب"
    }
  }
};

// --- Mock Data ---
const categoriesByPet = {
  dog: [
    { id: 'food', labelEn: 'Food', labelAr: 'طعام' },
    { id: 'treats', labelEn: 'Treats', labelAr: 'مكافآت' },
    { id: 'toys', labelEn: 'Toys', labelAr: 'ألعاب' },
    { id: 'leashes', labelEn: 'Leashes & Collars', labelAr: 'أطواق ومقاوِد' },
    { id: 'flea', labelEn: 'Flea & Tick', labelAr: 'القراد والبراغيث' },
    { id: 'beds', labelEn: 'Beds', labelAr: 'أسرة' },
    { id: 'crates', labelEn: 'Crates & Gates', labelAr: 'أقفاص وبوابات' },
    { id: 'vitamins', labelEn: 'Vitamins', labelAr: 'فيتامينات' }
  ],
  cat: [
    { id: 'food', labelEn: 'Food', labelAr: 'طعام' },
    { id: 'litter', labelEn: 'Litter', labelAr: 'رمل' },
    { id: 'toys', labelEn: 'Toys', labelAr: 'ألعاب' },
    { id: 'treats', labelEn: 'Treats', labelAr: 'مكافآت' },
    { id: 'trees', labelEn: 'Trees & Condos', labelAr: 'أشجار ومنازل' },
    { id: 'health', labelEn: 'Health', labelAr: 'صحة' },
    { id: 'bowls', labelEn: 'Bowls', labelAr: 'أوعية' }
  ],
  bird: [
    { id: 'food', labelEn: 'Food', labelAr: 'طعام' },
    { id: 'cages', labelEn: 'Cages', labelAr: 'أقفاص' },
    { id: 'toys', labelEn: 'Toys', labelAr: 'ألعاب' }
  ],
  fish: [
    { id: 'food', labelEn: 'Food', labelAr: 'طعام' },
    { id: 'tanks', labelEn: 'Tanks', labelAr: 'أحواض' },
    { id: 'decor', labelEn: 'Decor', labelAr: 'زينة' }
  ]
};

const allProductsMaster = [
  // DOGS
  { 
    id: '101', nameEn: "Royal Canin Mini Adult", nameAr: "رويال كانين ميني", price: 18.500, petType: "dog", category: "food", image: "https://images.unsplash.com/photo-1589924691195-41432c84c161?w=400", rating: 4.8, reviews: 1245,
    details: "Designed for small breed dogs (weight up to 10 kg) over 10 months old. Helps maintain ideal weight and promotes healthy skin and coat.",
    ingredients: "Dehydrated poultry protein, maize, maize flour, animal fats, maize gluten.",
    brand: "Royal Canin is a global leader in pet health nutrition."
  },
  { 
    id: '102', nameEn: "KONG Classic Dog Toy", nameAr: "لعبة كونغ الكلاسيكية", price: 5.500, petType: "dog", category: "toys", image: "https://images.unsplash.com/photo-1576201836106-db1758fd1c97?w=400", rating: 4.9, reviews: 850,
    details: "The gold standard of dog toys. Super-bouncy, red natural rubber compound is perfect for dogs that like to chew.",
    ingredients: "Natural Rubber",
    brand: "KONG Company"
  },
  { id: '103', nameEn: "Pedigree Dentastix", nameAr: "بيديجري دينتاستيكس", price: 3.200, petType: "dog", category: "treats", image: "https://images.unsplash.com/photo-1601758228041-f3b2795255f1?w=400", rating: 4.7, reviews: 300, details: "Daily oral care treats that are clinically proven to help reduce tartar build-up." },
  { id: '104', nameEn: "Heavy Duty Leash", nameAr: "مقود قوي", price: 4.500, petType: "dog", category: "leashes", image: "https://images.unsplash.com/photo-1551651056-2cb4d5c9e332?w=400", rating: 4.5, reviews: 120, details: "5ft durable nylon rope leash with reflective threads for night walks." },
  { id: '105', nameEn: "Orthopedic Dog Bed", nameAr: "سرير عظمي للكلاب", price: 22.000, petType: "dog", category: "beds", image: "https://images.unsplash.com/photo-1591946614720-90a587da4a36?w=400", rating: 4.9, reviews: 50, details: "Memory foam base for superior comfort and joint relief." },
  { id: '106', nameEn: "Flea & Tick Spray", nameAr: "بخاخ البراغيث", price: 8.500, petType: "dog", category: "flea", image: "https://images.unsplash.com/photo-1628009368231-76033527212e?w=400", rating: 4.6, reviews: 200, details: "Fast acting formula to kill fleas and ticks on contact." },
  
  // CATS
  { 
    id: '201', nameEn: "Whiskas Wet Food", nameAr: "طعام ويسكاس رطب", price: 0.450, petType: "cat", category: "food", image: "https://images.unsplash.com/photo-1583337130417-3346a1be7dee?w=400", rating: 4.7, reviews: 900,
    details: "100% complete and balanced nutritional pet food for adult cats (1+ years).",
    ingredients: "Meat and animal derivatives, fish and fish derivatives (including 4% salmon).",
    brand: "Whiskas"
  },
  { id: '202', nameEn: "Multi-Level Cat Tree", nameAr: "شجرة قطط", price: 35.000, petType: "cat", category: "trees", image: "https://images.unsplash.com/photo-1545249390-6bdfa286032f?w=400", rating: 4.8, reviews: 450, details: "Features multiple platforms, scratching posts, and a cozy condo." },
  { id: '203', nameEn: "Sheba Chicken Pate", nameAr: "شيبا باتيه دجاج", price: 0.600, petType: "cat", category: "food", image: "https://images.unsplash.com/photo-1623366302587-b38b1ddaefd9?w=400", rating: 4.9, reviews: 200, details: "Exquisite fine flakes in a divine melting jelly." },
  { id: '204', nameEn: "Clumping Cat Litter", nameAr: "رمل قطط متكتل", price: 4.200, petType: "cat", category: "litter", image: "https://images.unsplash.com/photo-1632236543242-2b63488556f8?w=400", rating: 4.6, reviews: 120, details: "Highly absorbent and odour locking cat litter." },
  { id: '205', nameEn: "Ceramic Bowl Set", nameAr: "مجموعة أوعية سيراميك", price: 6.500, petType: "cat", category: "bowls", image: "https://images.unsplash.com/photo-1585846416120-3a7354ed7d65?w=400", rating: 4.7, reviews: 80, details: "Set of 2 ceramic bowls with bamboo stand." },

  // BIRDS & FISH
  { id: '301', nameEn: "Premium Bird Seeds", nameAr: "بذور طيور ممتازة", price: 2.500, petType: "bird", category: "food", image: "https://images.unsplash.com/photo-1610419885834-023ca4162985?w=400", rating: 4.6, reviews: 150, details: "Nutrient-rich blend for all types of small birds." },
  { id: '401', nameEn: "Goldfish Flakes", nameAr: "رقائق السمك الذهبي", price: 1.800, petType: "fish", category: "food", image: "https://images.unsplash.com/photo-1522069169874-c58ec4b76be5?w=400", rating: 4.5, reviews: 80, details: "Complete balanced nutrition for goldfish." },
];

const mockServices = [
  { id: 's1', titleEn: "Full Grooming Spa", titleAr: "سبا وتجميل كامل", price: 15.000, duration: "60 min", icon: <Scissors size={24}/>, color: "bg-purple-100 text-purple-600", desc: "Bath, haircut, blow dry, nail trim & ear cleaning." },
  { id: 's2', titleEn: "Vet Checkup", titleAr: "فحص بيطري", price: 20.000, duration: "30 min", icon: <Stethoscope size={24}/>, color: "bg-blue-100 text-blue-600", desc: "Complete health assessment by certified veterinarians." },
  { id: 's3', titleEn: "Dog Walking", titleAr: "تمشية الكلاب", price: 5.000, duration: "45 min", icon: <Dog size={24}/>, color: "bg-orange-100 text-orange-600", desc: "Professional walkers to keep your pet active and happy." },
  { id: 's4', titleEn: "Nail Trimming", titleAr: "تقليم الأظافر", price: 3.000, duration: "15 min", icon: <Sparkles size={24}/>, color: "bg-pink-100 text-pink-600", desc: "Quick and safe nail trimming for cats and dogs." },
  { id: 's5', titleEn: "Pet Training", titleAr: "تدريب الحيوانات", price: 25.000, duration: "1 hour", icon: <Shield size={24}/>, color: "bg-emerald-100 text-emerald-600", desc: "Behavioral training sessions with experts." },
];

const mockOrders = [
  { id: 'ORD-7782', date: '10 Jan 2026', total: 24.500, status: 'Delivered', items: 3 },
  { id: 'ORD-9921', date: '12 Jan 2026', total: 8.200, status: 'In Transit', items: 1 }
];

const mockAddresses = [
  { id: 1, type: "Home", text: "Flat 402, Bldg 120, Road 345, Manama, Bahrain" },
  { id: 2, type: "Office", text: "Office 20, Seef Tower, Seef District, Bahrain" }
];

const mockNotifications = [
  { id: 1, title: "Order Shipped", body: "Your order #ORD-7782 has been shipped.", time: "2h ago" },
  { id: 2, title: "New Offer", body: "Get 20% off on all Dog Food today!", time: "1d ago" }
];

const searchTerms = ["Search for 'Dog Food'", "Search for 'Cat Toys'", "Search for 'Bird Cages'", "Search for 'Vet Services'", "Search for 'Treats'"];

const heroSlides = [
  { 
    id: 1, 
    title: "Unconditional Love", 
    subtitle: "Cherish every moment with your best friend.",
    image: "https://images.unsplash.com/photo-1544568100-847a948585b9?w=800&q=80",
    button: "Shop Essentials"
  },
  { 
    id: 2, 
    title: "Nature's Touch", 
    subtitle: "Organic and healthy choices for them.",
    image: "https://images.unsplash.com/photo-1519052537078-e6302a4968d4?w=800&q=80", 
    button: "View Offers"
  },
  { 
    id: 3, 
    title: "Gentle Care", 
    subtitle: "Professional grooming with love.",
    image: "https://images.unsplash.com/photo-1516734212186-a967f81ad0d7?w=800&q=80",
    button: "Book Service"
  }
];

// --- Styles Injection ---
const AppStyles = () => (
  <style>{`
    @keyframes float { 0% { transform: translateY(0px); } 50% { transform: translateY(-10px); } 100% { transform: translateY(0px); } }
    @keyframes wiggle { 0%, 100% { transform: rotate(-3deg); } 50% { transform: rotate(3deg); } }
    @keyframes slide-up-fade { from { opacity: 0; transform: translateY(20px); } to { opacity: 1; transform: translateY(0); } }
    @keyframes expand { from { width: 0; opacity: 0; } to { width: 4rem; opacity: 1; } }
    @keyframes fade-in { from { opacity: 0; } to { opacity: 1; } }
    @keyframes fade-out { from { opacity: 1; } to { opacity: 0; visibility: hidden; } }
    
    .animate-float { animation: float 3s ease-in-out infinite; }
    .animate-wiggle { animation: wiggle 2s ease-in-out infinite; }
    .animate-slide-up-fade { animation: slide-up-fade 0.8s ease-out forwards; }
    .animate-expand { animation: expand 0.8s ease-out forwards; }
    .animate-fade-in { animation: fade-in 0.5s ease-out forwards; }
    .animate-fade-in-delayed { animation: fade-in 1s ease-out 0.5s forwards; }
    .animate-fade-out { animation: fade-out 0.5s ease-in 3.5s forwards; }
    
    @keyframes blink { 0%, 90%, 100% { transform: scaleY(1); } 95% { transform: scaleY(0.1); } }
    @keyframes tail-wag { 0%, 100% { transform: rotate(0deg); } 50% { transform: rotate(20deg); } }
    @keyframes swim { 0%, 100% { transform: translateX(0); } 50% { transform: translateX(5px); } }
    @keyframes wing-flap { 0%, 100% { transform: scaleY(1); } 50% { transform: scaleY(0.6); } }

    .animate-blink { animation: blink 4s infinite; transform-origin: center; }
    .animate-tail { animation: tail-wag 2s ease-in-out infinite; transform-origin: bottom left; }
    .animate-swim { animation: swim 3s ease-in-out infinite; }
    .animate-wing { animation: wing-flap 0.5s ease-in-out infinite; transform-origin: center; }

    .no-scrollbar::-webkit-scrollbar { display: none; }
    .no-scrollbar { -ms-overflow-style: none; scrollbar-width: none; }
  `}</style>
);

// --- Custom Components ---

const NatureArtBackground = ({ opacity = 0.2, showSkyline = false }) => (
  <div className="absolute inset-0 overflow-hidden pointer-events-none">
    <div className="absolute inset-0 bg-gradient-to-b from-emerald-800 to-emerald-600 z-0"></div>
    <div className={`absolute inset-0 z-0 text-emerald-900 mix-blend-multiply transition-opacity duration-1000`} style={{opacity}}>
       <svg viewBox="0 0 400 120" className="absolute bottom-0 w-full h-full" preserveAspectRatio="none">
          <path d="M0,120 L0,80 Q50,40 100,80 T200,80 T300,60 T400,90 L400,120 Z" fill="currentColor"/>
          <path d="M0,120 L0,100 Q80,70 160,100 T320,100 T400,80 L400,120 Z" fill="currentColor" opacity="0.6"/>
          <circle cx="40" cy="90" r="3" fill="#FCD34D" opacity="0.8"/>
          <circle cx="350" cy="100" r="4" fill="#F472B6" opacity="0.8"/>
          <circle cx="200" cy="110" r="3" fill="#A78BFA" opacity="0.8"/>
          {showSkyline && (
            <g transform="translate(0, 20)" opacity="0.4" fill="white">
               <path d="M180,100 L190,40 L200,100 Z"/>
               <path d="M205,100 L215,40 L225,100 Z"/>
               <rect x="140" y="50" width="20" height="50"/>
               <rect x="240" y="60" width="15" height="40"/>
            </g>
          )}
       </svg>
       <div className="absolute top-2 left-4 text-emerald-300 opacity-30 animate-float"><Leaf size={16} className="rotate-45"/></div>
       <div className="absolute top-10 right-10 text-emerald-300 opacity-20 animate-float" style={{animationDelay: '1s'}}><Leaf size={12} className="-rotate-12"/></div>
    </div>
  </div>
);

const AnimatedCatLogo = ({ size = "normal" }) => {
  const scale = size === "large" ? 2 : 1;
  return (
    <div className={`relative flex items-end justify-center`} style={{ width: 60 * scale, height: 50 * scale }}>
      <svg className="drop-shadow-lg" width={50 * scale} height={50 * scale} viewBox="0 0 100 100">
         <path d="M70,70 Q90,50 80,30" fill="none" stroke="white" strokeWidth="4" strokeLinecap="round" className="animate-tail" />
         <path d="M30,80 Q20,80 20,60 Q20,30 50,30 Q80,30 80,60 Q80,80 70,80 Z" fill="white" />
         <circle cx="50" cy="40" r="22" fill="white" />
         <path d="M30,25 L35,5 L50,25 Z" fill="white" />
         <path d="M33,23 L36,10 L45,23 Z" fill="#F472B6" />
         <path d="M70,25 L65,5 L50,25 Z" fill="white" />
         <path d="M67,23 L64,10 L55,23 Z" fill="#F472B6" />
         <circle cx="43" cy="38" r="3" fill="#10B981" />
         <circle cx="57" cy="38" r="3" fill="#10B981" />
         <circle cx="43" cy="38" r="1" fill="black" className="animate-blink"/>
         <circle cx="57" cy="38" r="1" fill="black" className="animate-blink"/>
         <circle cx="50" cy="45" r="1.5" fill="#F472B6" />
         <path d="M48,48 Q50,50 52,48" fill="none" stroke="black" strokeWidth="1" />
         <path d="M38,46 L30,44" stroke="#94A3B8" strokeWidth="0.5" />
         <path d="M38,47 L30,48" stroke="#94A3B8" strokeWidth="0.5" />
         <path d="M62,46 L70,44" stroke="#94A3B8" strokeWidth="0.5" />
         <path d="M62,47 L70,48" stroke="#94A3B8" strokeWidth="0.5" />
         <path d="M35,60 Q50,65 65,60" fill="none" stroke="#EF4444" strokeWidth="3" />
         <circle cx="50" cy="63" r="3" fill="#FCD34D" stroke="#B45309" strokeWidth="0.5" className="animate-wiggle" />
      </svg>
    </div>
  );
};

const LiveDog = () => (
  <svg viewBox="0 0 100 100" className="w-16 h-16 drop-shadow-md">
    <g className="animate-bounce">
      <circle cx="50" cy="50" r="30" fill="#FCD34D" stroke="#B45309" strokeWidth="1"/>
      <path d="M22,35 L18,15 L40,28" fill="#D97706" stroke="#B45309" strokeWidth="1"/>
      <path d="M78,35 L82,15 L60,28" fill="#D97706" stroke="#B45309" strokeWidth="1"/>
      <ellipse cx="50" cy="55" rx="12" ry="10" fill="#FEF3C7" />
      <circle cx="42" cy="45" r="3" fill="#1F2937"/>
      <circle cx="58" cy="45" r="3" fill="#1F2937"/>
      <circle cx="50" cy="52" r="3" fill="#1F2937"/>
      <path d="M46,62 Q50,72 54,62" fill="#F472B6" className="animate-wiggle" style={{transformOrigin: 'top center'}}/>
    </g>
  </svg>
);

const LiveCat = () => (
  <svg viewBox="0 0 100 100" className="w-16 h-16 drop-shadow-md">
    <g className="animate-pulse-soft">
      <circle cx="50" cy="50" r="28" fill="white" stroke="#E5E7EB" strokeWidth="1"/>
      <path d="M30,30 L25,10 L45,25" fill="#F97316" stroke="#E5E7EB" strokeWidth="1"/>
      <path d="M70,30 L75,10 L55,25" fill="#1F2937" stroke="#E5E7EB" strokeWidth="1"/>
      <ellipse cx="42" cy="48" rx="3" ry="4" fill="#3B82F6"/>
      <ellipse cx="58" cy="48" rx="3" ry="4" fill="#3B82F6"/>
      <path d="M48,55 L52,55 L50,58 Z" fill="#F472B6"/>
      <line x1="30" y1="55" x2="15" y2="52" stroke="#9CA3AF" strokeWidth="1" className="animate-wiggle"/>
      <line x1="70" y1="55" x2="85" y2="52" stroke="#9CA3AF" strokeWidth="1" className="animate-wiggle"/>
    </g>
  </svg>
);

const LiveBird = () => (
  <svg viewBox="0 0 100 100" className="w-16 h-16 drop-shadow-md">
    <g className="animate-float">
      <path d="M30,50 Q50,20 70,50 Q50,80 30,50" fill="#EF4444" stroke="#991B1B" strokeWidth="1"/>
      <path d="M40,50 Q20,20 40,40" fill="#3B82F6" stroke="#1D4ED8" strokeWidth="1" className="animate-wing"/>
      <path d="M60,50 Q80,20 60,40" fill="#FCD34D" stroke="#B45309" strokeWidth="1" className="animate-wing"/>
      <circle cx="60" cy="45" r="3" fill="white"/>
      <circle cx="60" cy="45" r="1" fill="black"/>
      <path d="M70,50 L80,55 L70,60" fill="#1F2937"/>
    </g>
  </svg>
);

const LiveFish = () => (
  <svg viewBox="0 0 100 100" className="w-16 h-16 drop-shadow-md">
    <g className="animate-swim">
      <path d="M80,50 Q60,20 30,50 Q60,80 80,50" fill="#F97316" stroke="#C2410C" strokeWidth="1"/>
      <path d="M50,28 Q45,50 50,72" fill="none" stroke="white" strokeWidth="6" strokeLinecap="round"/>
      <path d="M70,40 Q65,50 70,60" fill="none" stroke="white" strokeWidth="5" strokeLinecap="round"/>
      <path d="M30,50 L10,30 L10,70 Z" fill="#F97316" stroke="#C2410C" strokeWidth="1"/>
      <circle cx="75" cy="45" r="2" fill="black"/>
      <circle cx="90" cy="40" r="2" fill="#BAE6FD" className="animate-float" style={{animationDuration: '2s'}}/>
      <circle cx="95" cy="30" r="1.5" fill="#BAE6FD" className="animate-float" style={{animationDuration: '3s'}}/>
    </g>
  </svg>
);

const BenefitPayLogo = () => (
  <div className="w-10 h-10 rounded-lg bg-gradient-to-br from-[#A41A38] to-[#7a1228] flex flex-col items-center justify-center text-white shadow-sm border border-white/10">
    <span className="font-bold text-[8px] leading-tight">Benefit</span>
    <span className="font-bold text-[10px] leading-tight">Pay</span>
  </div>
);

// --- SplashScreen Component ---
const SplashScreen = () => (
  <div className="fixed inset-0 flex flex-col items-center justify-center z-[100] animate-fade-out pointer-events-none" style={{ animationDelay: '3s', animationFillMode: 'forwards' }}>
    <NatureArtBackground opacity={0.4} showSkyline={true} />
    <div className="flex flex-col items-center justify-center h-full relative z-10 -mt-10">
       <div className="opacity-0 animate-fade-in-delayed scale-150 drop-shadow-lg">
          <AnimatedCatLogo size="large" />
       </div>
       <h1 className="text-5xl font-serif font-bold text-slate-800 mt-6 tracking-widest opacity-0 animate-slide-up-fade drop-shadow-md" style={{animationDelay: '0.5s'}}>PAWZY</h1>
       <div className="h-0.5 w-16 bg-emerald-500 mt-3 mb-4 opacity-0 animate-expand" style={{animationDelay: '1s'}}></div>
       <p className="text-emerald-700 text-lg uppercase tracking-[0.2em] font-bold opacity-0 animate-fade-in drop-shadow-sm" style={{animationDelay: '1.2s'}}>Welcome to Pawzy</p>
       <p className="text-emerald-600/80 text-[10px] mt-2 uppercase tracking-widest font-medium opacity-0 animate-fade-in" style={{animationDelay: '1.5s'}}>Bahrain's Pet Sanctuary</p>
    </div>
  </div>
);

// --- Sub-View Layout Component ---
const SubViewLayout = ({ title, onBack, children }) => (
  <div className="bg-white min-h-screen animate-fade-in pb-24">
    <div className="sticky top-0 bg-white z-30 border-b border-slate-100 shadow-sm p-4 flex items-center gap-2">
      <button onClick={onBack}><ChevronLeft size={24} className="text-slate-600"/></button>
      <h2 className="text-xl font-bold text-slate-800">{title}</h2>
    </div>
    <div className="p-4">{children}</div>
  </div>
);

// --- Settings Page Component ---
const SettingsView = ({ t, onBack, title, content }) => (
  <div className="bg-white min-h-screen animate-fade-in pb-24">
    <div className="sticky top-0 bg-white z-30 border-b border-slate-100 shadow-sm p-4 flex items-center gap-2">
      <button onClick={onBack}><ChevronLeft size={24} className="text-slate-600"/></button>
      <h2 className="text-xl font-bold text-slate-800">{title}</h2>
    </div>
    <div className="p-6 text-slate-600 leading-relaxed">
      {content}
    </div>
  </div>
);

// --- Header Component ---
const Header = ({ setProducts, setView, setLang, cartCount, isRTL, lang, searchTermIndex }) => (
  <div className="sticky top-0 z-50 overflow-hidden shadow-md">
     <NatureArtBackground opacity={0.3} showSkyline={false} />
     <div className="relative z-10">
       <div className="flex items-center justify-between px-4 py-3 pb-2 text-white">
          <div className="flex items-center gap-3 cursor-pointer" onClick={() => { if(setProducts) setProducts([]); setView('home'); }}>
             <AnimatedCatLogo />
             <div className="flex flex-col -ml-2">
                <span className="font-bold text-xl tracking-tight leading-none drop-shadow-md text-white">Pawzy</span>
                <span className="text-[9px] text-emerald-200 uppercase tracking-widest font-medium">Bahrain</span>
             </div>
          </div>
          <div className="flex items-center gap-4">
             <button onClick={() => setLang(l => l === 'en' ? 'ar' : 'en')} className="font-bold text-xs text-emerald-100 hover:text-white uppercase transition-colors">{lang}</button>
             <div className="relative cursor-pointer" onClick={() => setView('cart')}>
                <ShoppingBag className="text-white drop-shadow-md" size={26} /> 
                <span className="absolute -top-1 -right-1 bg-[#F3A847] text-[#232f3e] text-[10px] w-4 h-4 rounded-full flex items-center justify-center font-bold shadow-sm">{cartCount}</span>
             </div>
          </div>
       </div>
       <div className="px-4 pb-4">
          <div className="flex bg-white/95 backdrop-blur-sm rounded-xl overflow-hidden h-11 shadow-lg relative items-center ring-1 ring-black/5">
             <div className="bg-slate-50/50 px-3 h-full flex items-center border-r border-slate-200 text-xs text-slate-500 font-bold whitespace-nowrap">All</div>
             <div className="flex-1 relative h-full overflow-hidden">
                <div className={`absolute top-0 left-0 w-full h-full flex items-center px-3 text-slate-500 pointer-events-none transition-transform duration-500 ${isRTL ? 'text-right' : 'text-left'}`}>
                  <span className="animate-fade-in-up key={searchTermIndex}">{searchTerms[searchTermIndex]}</span>
                </div>
             </div>
             <button className="bg-[#F3A847] w-12 h-full flex items-center justify-center hover:bg-[#e69936] transition-colors"><Search size={22} className="text-[#232f3e]"/></button>
          </div>
       </div>
     </div>
  </div>
);

// --- Product Slider ---
const ProductSlider = ({ products, addToCart, toggleWishlist, wishlist, isRTL, currency, onProductClick }) => {
  const scrollRef = useRef(null);
  const [isPaused, setIsPaused] = useState(false);

  useEffect(() => {
    const scrollContainer = scrollRef.current;
    if (!scrollContainer || products.length === 0) return;

    let animationId;
    const speed = 1;

    const animateScroll = () => {
      if (!isPaused) {
        if (scrollContainer.scrollLeft >= (scrollContainer.scrollWidth / 2)) {
          scrollContainer.scrollLeft = 0;
        } else {
          scrollContainer.scrollLeft += speed;
        }
      }
      animationId = requestAnimationFrame(animateScroll);
    };

    animationId = requestAnimationFrame(animateScroll);
    return () => cancelAnimationFrame(animationId);
  }, [isPaused, products]);

  if (!products || products.length === 0) return null;
  const displayProducts = [...products, ...products];

  return (
    <div className="relative mt-8 mb-4">
      <div className="flex justify-between items-center px-4 mb-3">
        <h3 className="font-bold text-lg text-slate-800 flex items-center gap-2">
          <Sparkles className="text-[#F3A847]" size={18}/>
          Recommended For You
        </h3>
      </div>
      <div 
        ref={scrollRef}
        className="flex gap-4 overflow-x-auto px-4 pb-4 no-scrollbar"
        onTouchStart={() => setIsPaused(true)}
        onTouchEnd={() => setIsPaused(false)}
        onMouseEnter={() => setIsPaused(true)}
        onMouseLeave={() => setIsPaused(false)}
        style={{ scrollBehavior: isPaused ? 'auto' : 'unset' }}
      >
        {displayProducts.map((p, idx) => (
          <div 
            key={`${p.id}-${idx}`} 
            onClick={() => onProductClick(p)} 
            className="min-w-[160px] bg-white p-3 rounded-xl border border-slate-100 shadow-sm flex flex-col relative group shrink-0 cursor-pointer active:scale-95 transition-transform"
          >
             <button 
                onClick={(e) => { e.stopPropagation(); toggleWishlist(p.id); }}
                className="absolute top-2 right-2 w-7 h-7 rounded-full bg-white/80 flex items-center justify-center shadow-sm z-10 hover:bg-white"
             >
                <Heart size={14} className={wishlist.includes(p.id) ? "fill-red-500 text-red-500" : "text-slate-400"} />
             </button>
             
             <div className="h-28 flex items-center justify-center bg-slate-50 rounded-lg p-2 mb-2">
               <img src={p.image} className="max-h-full max-w-full object-contain mix-blend-multiply" alt={p.nameEn}/>
             </div>
             
             <h4 className="text-xs font-bold text-slate-800 line-clamp-2 h-8 mb-1">{isRTL ? p.nameAr : p.nameEn}</h4>
             <div className="flex justify-between items-end mt-auto">
               <span className="font-bold text-emerald-700">{p.price.toFixed(3)} {currency}</span>
               <button 
                  onClick={(e) => { e.stopPropagation(); addToCart(p); }}
                  className="w-8 h-8 bg-[#FFD814] rounded-full flex items-center justify-center shadow-sm text-slate-900 hover:bg-[#F7CA00]"
               >
                 <ShoppingBasket size={16}/>
               </button>
             </div>
          </div>
        ))}
      </div>
    </div>
  );
};

// --- Tracking Sub-View ---
const OrderTrackingView = ({ onBack, order }) => {
  return (
    <div className="bg-white min-h-screen animate-fade-in pb-24">
      <div className="sticky top-0 bg-white z-30 border-b border-slate-100 shadow-sm p-4 flex items-center gap-2">
        <button onClick={onBack}><ChevronLeft size={24} className="text-slate-600"/></button>
        <h2 className="text-xl font-bold text-slate-800">Track Order #{order?.id.split('-')[1] || '---'}</h2>
      </div>
      <div className="p-6">
        <div className="bg-emerald-50 border border-emerald-100 rounded-xl p-4 mb-8 flex items-center gap-4">
           <Truck size={32} className="text-emerald-600"/>
           <div>
              <div className="font-bold text-emerald-900">Processing</div>
              <div className="text-xs text-emerald-700">Estimated Delivery: Tomorrow</div>
           </div>
        </div>
        
        <div className="relative pl-8 space-y-8 before:absolute before:left-3 before:top-2 before:h-full before:w-0.5 before:bg-slate-200">
           <div className="relative">
              <div className="absolute -left-[29px] top-0 w-6 h-6 rounded-full bg-emerald-500 border-4 border-white shadow-sm"></div>
              <div className="font-bold text-slate-800">Order Placed</div>
              <div className="text-xs text-slate-500">{order?.date || 'Just now'}</div>
           </div>
           <div className="relative opacity-50">
              <div className="absolute -left-[29px] top-0 w-6 h-6 rounded-full bg-slate-300 border-4 border-white shadow-sm"></div>
              <div className="font-bold text-slate-800">Shipped</div>
              <div className="text-xs text-slate-500">Pending</div>
           </div>
           <div className="relative opacity-50">
              <div className="absolute -left-[29px] top-0 w-6 h-6 rounded-full bg-slate-300 border-4 border-white shadow-sm"></div>
              <div className="font-bold text-slate-800">Delivered</div>
              <div className="text-xs text-slate-500">Pending</div>
           </div>
        </div>
      </div>
    </div>
  );
};

// --- Main App ---

export default function PawzyApp() {
  const [showSplash, setShowSplash] = useState(true);
  const [lang, setLang] = useState('en');
  const [view, setView] = useState('home'); 
  const [user, setUser] = useState(null);
  const [cart, setCart] = useState([]);
  const [products, setProducts] = useState([]);
  const [wishlist, setWishlist] = useState([]);
  const [toastMessage, setToastMessage] = useState(null);
  const [checkoutStep, setCheckoutStep] = useState(0); 
  const [paymentMethod, setPaymentMethod] = useState('benefit'); 
  const [searchTermIndex, setSearchTermIndex] = useState(0);
  const [currentSlide, setCurrentSlide] = useState(0);
  const [isRegistering, setIsRegistering] = useState(false);
  const [selectedProduct, setSelectedProduct] = useState(null);
  const [selectedOrder, setSelectedOrder] = useState(null);
  const [selectedPet, setSelectedPet] = useState('all');
  const [selectedCategory, setSelectedCategory] = useState('all');
  const [activeSettingsPage, setActiveSettingsPage] = useState(null);
  const [quantity, setQuantity] = useState(1);
  const [activeTab, setActiveTab] = useState('desc');
  
  // Real-time Firestore Sync
  const [orders, setOrders] = useState([]);

  // Auth & Init
  useEffect(() => {
    const initAuth = async () => {
      try {
        if (typeof __initial_auth_token !== 'undefined' && __initial_auth_token) {
          await signInWithCustomToken(auth, __initial_auth_token);
        } else {
          await signInAnonymously(auth);
        }
      } catch (e) {
        console.error("Auth Init Error", e);
      }
    };
    initAuth();

    const unsubscribe = onAuthStateChanged(auth, (currentUser) => {
      if (currentUser) {
        setUser({
          name: currentUser.displayName || "Pet Lover",
          email: currentUser.email,
          photo: currentUser.photoURL || "https://i.pravatar.cc/150?u=pawzy",
          uid: currentUser.uid
        });
        
        // Setup Realtime Orders Listener
        const ordersRef = collection(db, 'artifacts', appId, 'users', currentUser.uid, 'orders');
        const q = query(ordersRef, orderBy('createdAt', 'desc'));
        
        const unsubOrders = onSnapshot(q, (snapshot) => {
           const loadedOrders = snapshot.docs.map(doc => ({
             id: doc.id,
             ...doc.data()
           }));
           setOrders(loadedOrders);
        }, (error) => {
           console.error("Orders Listener Error", error);
           setOrders(mockOrders); // Fallback
        });

        return () => unsubOrders();
      } else {
        setUser(null);
        setOrders([]);
      }
    });
    return () => unsubscribe();
  }, []);

  const t = translations[lang];
  const isRTL = lang === 'ar';

  const shuffleArray = (array) => {
    let currentIndex = array.length, randomIndex;
    while (currentIndex !== 0) {
      randomIndex = Math.floor(Math.random() * currentIndex);
      currentIndex--;
      [array[currentIndex], array[randomIndex]] = [array[randomIndex], array[currentIndex]];
    }
    return array;
  };

  useEffect(() => {
    AppStyles();
    // Dynamic Product Fetching (Admin Ready)
    const fetchProducts = async () => {
      try {
        const q = query(collection(db, 'artifacts', appId, 'public', 'data', 'products'));
        const snapshot = await getDocs(q);
        if (!snapshot.empty) {
          const dbProducts = snapshot.docs.map(d => ({id: d.id, ...d.data()}));
          setProducts(shuffleArray(dbProducts));
        } else {
          setProducts(shuffleArray([...allProductsMaster])); // Fallback to Mock
        }
      } catch (e) {
        console.error("Error fetching products:", e);
        setProducts(shuffleArray([...allProductsMaster])); // Fallback to Mock
      }
      setShowSplash(false);
    };

    setTimeout(fetchProducts, 3500); 

    const searchInterval = setInterval(() => {
      setSearchTermIndex((prev) => (prev + 1) % searchTerms.length);
    }, 3000);

    const slideInterval = setInterval(() => {
      setCurrentSlide((prev) => (prev + 1) % heroSlides.length);
    }, 5000);

    return () => {
      clearInterval(searchInterval);
      clearInterval(slideInterval);
    };
  }, []);

  useEffect(() => {
    if (toastMessage) {
      const timer = setTimeout(() => setToastMessage(null), 3000);
      return () => clearTimeout(timer);
    }
  }, [toastMessage]);

  const handleLogin = async (e) => {
    if(e) e.preventDefault();
    setView('home');
  };

  const addToCart = (product, qty = 1) => {
    const itemsToAdd = Array(qty).fill(product);
    setCart([...cart, ...itemsToAdd]);
    setToastMessage(`Added ${qty} ${isRTL ? product.nameAr : product.nameEn} to bag`);
  };

  const handleBuyNow = (product) => {
    setCart([product]); 
    setCheckoutStep(1); 
    setView('cart');
  };

  const handlePlaceOrder = async () => {
    if (!user) {
       setToastMessage("Please login to place order");
       setView('account');
       return;
    }
    
    const newOrder = {
      items: cart,
      total: subtotal + (subtotal * VAT_RATE) + (subtotal > 20 ? 0 : 1.5),
      date: new Date().toLocaleDateString(),
      status: 'Placed',
      createdAt: serverTimestamp()
    };

    try {
      await addDoc(collection(db, 'artifacts', appId, 'users', user.uid, 'orders'), newOrder);
      setCart([]);
      setCheckoutStep(3);
    } catch (e) {
      console.error("Error placing order", e);
      setToastMessage("Failed to place order. Try again.");
    }
  };

  const removeFromCart = (index) => {
    const newCart = [...cart];
    newCart.splice(index, 1);
    setCart(newCart);
  };

  const toggleWishlist = (productId) => {
    setWishlist(prev => 
      prev.includes(productId) ? prev.filter(id => id !== productId) : [...prev, productId]
    );
  };

  const subtotal = cart.reduce((acc, item) => acc + item.price, 0);
  const vat = subtotal * VAT_RATE;
  const delivery = subtotal > 20 ? 0 : 1.5;
  const total = subtotal + vat + delivery;

  const filteredProducts = products.filter(p => {
    const petMatch = selectedPet === 'all' || p.petType === selectedPet;
    const catMatch = selectedCategory === 'all' || p.category === selectedCategory;
    return petMatch && catMatch;
  });

  const handleProductClick = (product) => {
     setSelectedProduct(product);
     setQuantity(1);
     setView('product');
  };

  const handleShare = (product) => {
    if (navigator.share) {
      navigator.share({
        title: product.nameEn,
        text: `Check out this ${product.nameEn} on Pawzy!`,
        url: window.location.href,
      }).catch(console.error);
    } else {
      setToastMessage("Link copied to clipboard!");
    }
  };

  if (view === 'settings_page') {
    return (
      <SettingsView 
        t={t} 
        onBack={() => setView('account')} 
        title={activeSettingsPage?.title} 
        content={activeSettingsPage?.content}
      />
    );
  }

  if (view === 'tracking') {
    return <OrderTrackingView onBack={() => setView('orders')} order={selectedOrder} />;
  }
  
  // --- SUB-VIEWS RENDERERS ---
  if (view === 'orders') {
    return (
      <SubViewLayout title={t.account.orders} onBack={() => setView('account')}>
        <div className="space-y-4">
           {(orders.length > 0 ? orders : mockOrders).map(order => (
              <div key={order.id} className="bg-white p-4 rounded-lg border border-slate-200 shadow-sm">
                 <div className="flex justify-between mb-2">
                    <span className="font-bold text-slate-800">#{order.id.split('-')[1] || order.id}</span>
                    <span className={`text-xs font-bold px-2 py-0.5 rounded bg-blue-100 text-blue-700`}>{order.status}</span>
                 </div>
                 <p className="text-xs text-slate-500 mb-4">Ordered on {order.date} • {Array.isArray(order.items) ? order.items.length : order.items} items</p>
                 <div className="relative flex justify-between items-center mb-4">
                    <div className="absolute top-1/2 left-0 w-full h-0.5 bg-slate-200 -z-10"></div>
                    <div className="w-6 h-6 rounded-full bg-emerald-500 text-white flex items-center justify-center text-[10px]"><CheckCircle size={12}/></div>
                    <div className="w-6 h-6 rounded-full bg-emerald-500 text-white flex items-center justify-center text-[10px]"><Truck size={12}/></div>
                    <div className="w-6 h-6 rounded-full bg-slate-200 text-slate-400 flex items-center justify-center text-[10px]"><Home size={12}/></div>
                 </div>
                 <div className="flex justify-between items-end">
                    <span className="font-bold text-lg">{order.total?.toFixed(3)} {CURRENCY}</span>
                    <button 
                      onClick={() => { setSelectedOrder(order); setView('tracking'); }}
                      className="bg-[#FFD814] px-4 py-2 rounded font-bold text-xs text-slate-900"
                    >
                      Track
                    </button>
                 </div>
              </div>
           ))}
        </div>
      </SubViewLayout>
    );
  }

  if (view === 'wishlist') {
    return (
      <SubViewLayout title={t.account.wishlist} onBack={() => setView('account')}>
        {wishlist.length === 0 ? (
          <div className="text-center py-20 text-slate-400">
            <Heart size={48} className="mx-auto mb-2 opacity-30"/>
            <p>Your wishlist is empty.</p>
          </div>
        ) : (
          <div className="grid grid-cols-2 gap-3">
            {allProductsMaster.filter(p => wishlist.includes(p.id)).map(product => (
              <div key={product.id} onClick={() => handleProductClick(product)} className="bg-white p-3 rounded-lg border border-slate-200 shadow-sm relative">
                 <button onClick={(e) => { e.stopPropagation(); toggleWishlist(product.id); }} className="absolute top-2 right-2"><Heart size={16} className="fill-red-500 text-red-500"/></button>
                 <img src={product.image} className="h-24 w-full object-contain mb-2 mix-blend-multiply" alt=""/>
                 <h4 className="text-xs font-bold line-clamp-1">{isRTL ? product.nameAr : product.nameEn}</h4>
                 <span className="text-emerald-700 font-bold text-sm">{product.price.toFixed(3)} {CURRENCY}</span>
              </div>
            ))}
          </div>
        )}
      </SubViewLayout>
    );
  }

  if (view === 'addresses') {
    return (
      <SubViewLayout title={t.account.addresses} onBack={() => setView('account')}>
        <button className="w-full border-2 border-dashed border-slate-300 rounded-lg p-4 flex items-center justify-center gap-2 text-slate-500 font-bold mb-6 hover:border-emerald-500 hover:text-emerald-500">
           <Plus size={20}/> Add New Address
        </button>
        <div className="space-y-3">
           {mockAddresses.map(addr => (
              <div key={addr.id} className="bg-white p-4 rounded-lg border border-slate-200 shadow-sm relative">
                 <div className="font-bold text-slate-800 mb-1">{addr.type}</div>
                 <p className="text-sm text-slate-600">{addr.text}</p>
                 <div className="mt-3 flex gap-4 text-xs font-bold text-blue-600">
                    <button>Edit</button>
                    <button className="text-red-500">Remove</button>
                 </div>
              </div>
           ))}
        </div>
      </SubViewLayout>
    );
  }

  if (view === 'wallet') {
    return (
      <SubViewLayout title={t.account.wallet} onBack={() => setView('account')}>
        <div className="bg-gradient-to-r from-emerald-600 to-teal-700 p-6 rounded-2xl text-white shadow-lg mb-6 relative overflow-hidden">
           <div className="absolute -right-4 -bottom-4 text-white/10"><Wallet size={100}/></div>
           <div className="relative z-10">
             <div className="text-sm opacity-80 mb-1">Balance</div>
             <div className="text-3xl font-bold mb-4">45.500 {CURRENCY}</div>
             <button className="bg-white/20 px-4 py-2 rounded-lg text-xs font-bold backdrop-blur-sm">+ Top Up</button>
           </div>
        </div>
        <h3 className="font-bold text-slate-800 mb-3">Linked Methods</h3>
        <div className="space-y-3">
           <div className="flex items-center gap-4 p-4 border border-slate-200 rounded-xl">
              <BenefitPayLogo />
              <div className="flex-1">
                 <div className="font-bold text-sm">BenefitPay</div>
                 <div className="text-xs text-slate-500">Linked •••• 8829</div>
              </div>
              <button className="text-red-500 text-xs font-bold">Unlink</button>
           </div>
        </div>
      </SubViewLayout>
    );
  }

  if (view === 'notifications') {
    return (
      <SubViewLayout title={t.account.notifications} onBack={() => setView('account')}>
        <div className="space-y-2">
           {mockNotifications.map(n => (
             <div key={n.id} className="bg-white p-4 border-b border-slate-100 flex gap-3">
                <div className="w-2 h-2 rounded-full bg-red-500 mt-2 shrink-0"></div>
                <div>
                   <h4 className="font-bold text-sm text-slate-800">{n.title}</h4>
                   <p className="text-xs text-slate-500 mb-1">{n.body}</p>
                   <span className="text-[10px] text-slate-400">{n.time}</span>
                </div>
             </div>
           ))}
        </div>
      </SubViewLayout>
    );
  }

  if (showSplash) {
    return (
      <>
        <AppStyles />
        <SplashScreen />
      </>
    );
  }

  return (
    <div className={`min-h-screen bg-slate-100 font-sans pb-20 ${isRTL ? 'rtl' : 'ltr'}`} dir={isRTL ? 'rtl' : 'ltr'}>
      <AppStyles />
      
      {toastMessage && (
        <div className="fixed top-24 left-1/2 transform -translate-x-1/2 bg-slate-800 text-white px-6 py-3 rounded-full shadow-xl z-[90] animate-fade-in flex items-center gap-2 text-sm font-bold">
           <CheckCircle size={16} className="text-green-400"/> {toastMessage}
        </div>
      )}

      {/* Conditionally Render Header based on View */}
      {view !== 'product' && (
        <Header 
          setProducts={setProducts}
          setView={setView}
          setLang={setLang}
          cartCount={cart.length}
          isRTL={isRTL}
          lang={lang}
          searchTermIndex={searchTermIndex}
        />
      )}

      {/* --- HOME VIEW --- */}
      {view === 'home' && (
        <div className="animate-fade-in">
           {/* IMAGE HERO SLIDER */}
           <div className="h-64 relative overflow-hidden bg-slate-900 group">
              {heroSlides.map((slide, index) => (
                <div key={slide.id} className={`absolute inset-0 transition-opacity duration-1000 ${index === currentSlide ? 'opacity-100 z-10' : 'opacity-0 z-0'}`}>
                  <img src={slide.image} className={`w-full h-full object-cover transition-transform duration-[5000ms] ease-out ${index === currentSlide ? 'scale-110' : 'scale-100'}`} alt="Hero" />
                  <div className="absolute inset-0 bg-gradient-to-r from-black/70 via-black/40 to-transparent"></div>
                  <div className="absolute inset-0 flex flex-col justify-center px-8 text-white">
                    <div className={`transform transition-all duration-1000 ${index === currentSlide ? 'translate-y-0 opacity-100' : 'translate-y-10 opacity-0'}`}>
                      <h2 className="text-4xl font-bold mb-2 font-serif drop-shadow-lg tracking-wide">{slide.title}</h2>
                      <p className="text-lg opacity-90 mb-6 max-w-[80%] font-light leading-relaxed">{slide.subtitle}</p>
                      <button onClick={() => setView(slide.id === 3 ? 'services' : 'shop')} className="bg-white text-slate-900 px-8 py-3 rounded-full font-bold text-sm shadow-xl hover:scale-105 transition-transform">{slide.button}</button>
                    </div>
                  </div>
                </div>
              ))}
           </div>

           {/* ANIMATED CATEGORIES */}
           <div className="-mt-12 relative z-10 px-4 grid grid-cols-4 gap-3 mb-8">
              {[
                {id: 'dog', component: <LiveDog/>, lbl: 'Dogs'},
                {id: 'cat', component: <LiveCat/>, lbl: 'Cats'},
                {id: 'bird', component: <LiveBird/>, lbl: 'Birds'},
                {id: 'fish', component: <LiveFish/>, lbl: 'Fish'}, 
              ].map((cat, i) => (
                <div 
                  key={cat.id} 
                  onClick={() => { setSelectedPet(cat.id); setSelectedCategory('all'); setView('shop'); }} 
                  className={`bg-white p-2 rounded-2xl shadow-lg flex flex-col items-center gap-1 cursor-pointer transition-transform hover:scale-105 border-b-4 border-emerald-500`}
                  style={{ animationDelay: `${i * 0.2}s` }}
                >
                   {cat.component}
                   <span className="text-[11px] font-bold text-slate-700 uppercase tracking-wider">{cat.lbl}</span>
                </div>
              ))}
           </div>

           {/* AUTO-SCROLLING SLIDER */}
           <ProductSlider 
              products={products} 
              addToCart={addToCart} 
              toggleWishlist={toggleWishlist} 
              wishlist={wishlist} 
              isRTL={isRTL} 
              currency={CURRENCY} 
              onProductClick={handleProductClick}
           />

           {/* GRID FEED */}
           <div className="px-3">
              <h3 className="font-bold text-lg mb-3 text-slate-800 flex items-center gap-2">{t.featured} <span className="h-px bg-slate-200 flex-1"></span></h3>
              <div className="grid grid-cols-2 gap-3">
                {products.map(product => (
                  <div key={product.id} onClick={() => handleProductClick(product)} className="bg-white p-3 rounded-lg shadow-sm border border-slate-200 flex flex-col justify-between h-full hover:shadow-lg transition-all cursor-pointer relative group">
                     <button onClick={(e) => { e.stopPropagation(); toggleWishlist(product.id); }} className="absolute top-2 right-2 w-8 h-8 rounded-full bg-white/80 z-20 flex items-center justify-center opacity-0 group-hover:opacity-100 transition-opacity">
                        <Heart size={16} className={wishlist.includes(product.id) ? "fill-red-500 text-red-500" : "text-slate-400"}/>
                     </button>
                     <div className="h-32 flex items-center justify-center mb-3 bg-slate-50 rounded-lg p-2 relative">
                       <img src={product.image} className="max-h-full max-w-full object-contain mix-blend-multiply transition-transform hover:scale-105" alt={product.nameEn} />
                       <button onClick={(e) => { e.stopPropagation(); addToCart(product); }} className="absolute bottom-2 right-2 w-8 h-8 bg-white rounded-full shadow-md flex items-center justify-center text-emerald-600 hover:bg-emerald-600 hover:text-white transition-colors">
                          <ShoppingBasket size={18}/>
                       </button>
                     </div>
                     <div>
                       <h4 className="text-sm text-slate-800 leading-tight line-clamp-2 h-9 mb-1 font-medium">{isRTL ? product.nameAr : product.nameEn}</h4>
                       <div className="flex items-center gap-1 mb-1">
                          <div className="flex text-[#F3A847]"><Star size={12} fill="currentColor"/><Star size={12} fill="currentColor"/><Star size={12} fill="currentColor"/><Star size={12} fill="currentColor"/><Star size={12} fill="currentColor" className="text-slate-300"/></div>
                          <span className="text-[10px] text-slate-400">({product.reviews})</span>
                       </div>
                       <div className="mb-2">
                          <span className="text-xs align-top font-bold text-slate-500">{CURRENCY}</span>
                          <span className="text-xl font-bold text-slate-900 mx-0.5">{product.price.toFixed(3).split('.')[0]}</span>
                          <span className="text-xs align-top font-bold text-slate-700">{product.price.toFixed(3).split('.')[1]}</span>
                       </div>
                       <div className="flex items-center gap-1 text-[10px] text-emerald-600 font-medium mb-1 bg-emerald-50 w-fit px-1.5 py-0.5 rounded"><Truck size={10}/><span>Free Delivery Tomorrow</span></div>
                     </div>
                  </div>
                ))}
              </div>
           </div>
        </div>
      )}

      {/* --- SHOP VIEW --- */}
      {view === 'shop' && (
        <div className="bg-white min-h-screen animate-fade-in pb-24">
           <div className="sticky top-[108px] bg-white z-30 border-b border-slate-100 shadow-sm">
             <div className="p-4">
               <div className="flex items-center gap-2 mb-3">
                 <button onClick={() => setView('home')} className="p-1"><ChevronLeft size={24}/></button>
                 <h2 className="text-xl font-bold capitalize">{selectedPet} Products</h2>
               </div>
               <div className="flex gap-2 overflow-x-auto pb-2 no-scrollbar">
                  <button onClick={() => setSelectedCategory('all')} className={`px-4 py-2 rounded-full text-xs font-bold whitespace-nowrap transition-colors border ${selectedCategory === 'all' ? 'bg-slate-900 text-white border-slate-900' : 'bg-white text-slate-600 border-slate-200'}`}>All</button>
                  {categoriesByPet[selectedPet] ? categoriesByPet[selectedPet].map(cat => (
                    <button key={cat.id} onClick={() => setSelectedCategory(cat.id)} className={`px-4 py-2 rounded-full text-xs font-bold whitespace-nowrap transition-colors border ${selectedCategory === cat.id ? 'bg-emerald-600 text-white border-emerald-600' : 'bg-white text-slate-600 border-slate-200'}`}>
                       {isRTL ? cat.labelAr : cat.labelEn}
                    </button>
                  )) : (
                    <span className="text-xs text-slate-400">No categories available</span>
                  )}
               </div>
             </div>
           </div>
           <div className="p-4 grid grid-cols-2 gap-3">
              {filteredProducts.length > 0 ? filteredProducts.map(product => (
                 <div key={product.id} onClick={() => handleProductClick(product)} className="bg-white p-3 rounded-lg border border-slate-100 flex flex-col justify-between h-full relative group shadow-sm hover:shadow-md transition-shadow">
                    <button onClick={(e) => { e.stopPropagation(); toggleWishlist(product.id); }} className="absolute top-2 right-2 w-8 h-8 rounded-full bg-slate-50 z-20 flex items-center justify-center">
                       <Heart size={16} className={wishlist.includes(product.id) ? "fill-red-500 text-red-500" : "text-slate-400"}/>
                    </button>
                    <div className="h-32 flex items-center justify-center mb-3 bg-slate-50 rounded-lg p-2">
                       <img src={product.image} className="max-h-full max-w-full object-contain mix-blend-multiply" alt={product.nameEn} />
                    </div>
                    <div>
                       <h4 className="text-sm text-slate-800 leading-tight line-clamp-2 h-9 mb-1 font-medium">{isRTL ? product.nameAr : product.nameEn}</h4>
                       <span className="font-bold text-emerald-700 block mb-2">{product.price.toFixed(3)} {CURRENCY}</span>
                       <button onClick={(e) => { e.stopPropagation(); addToCart(product); }} className="w-full bg-slate-900 text-white py-2 rounded-lg text-xs font-bold hover:bg-[#F3A847] hover:text-slate-900">Add to Bag</button>
                    </div>
                 </div>
              )) : (
                <div className="col-span-2 text-center py-10 text-slate-400">
                  <Package size={48} className="mx-auto mb-2 opacity-30"/>
                  <p>No products found in this category.</p>
                </div>
              )}
           </div>
        </div>
      )}

      {/* --- SERVICES VIEW --- */}
      {view === 'services' && (
        <div className="bg-white min-h-screen animate-fade-in pb-24">
          <div className="bg-[#232f3e] text-white p-6 rounded-b-[2rem] shadow-lg mb-6">
             <div className="flex items-center gap-3 mb-2">
               <Scissors className="text-[#F3A847]" size={32}/>
               <h2 className="text-2xl font-bold font-serif">Pet Services</h2>
             </div>
             <p className="text-slate-300 text-sm">Professional care for your beloved companions.</p>
          </div>
          <div className="px-4 space-y-4">
             {mockServices.map((service) => (
               <div key={service.id} className="bg-white border border-slate-100 p-4 rounded-2xl shadow-sm hover:shadow-md transition-shadow flex gap-4">
                  <div className={`w-16 h-16 rounded-2xl flex items-center justify-center shrink-0 ${service.color}`}>{service.icon}</div>
                  <div className="flex-1">
                     <h3 className="font-bold text-slate-800 text-lg mb-1">{isRTL ? service.titleAr : service.titleEn}</h3>
                     <p className="text-xs text-slate-500 mb-3 leading-relaxed">{service.desc}</p>
                     <div className="flex justify-between items-center">
                        <span className="font-bold text-slate-700">{service.price.toFixed(3)} {CURRENCY} <span className="text-[10px] font-normal text-slate-400">/ {service.duration}</span></span>
                        <button className="bg-slate-900 text-white px-4 py-2 rounded-lg text-xs font-bold hover:bg-[#F3A847] hover:text-slate-900 transition-colors">Book Now</button>
                     </div>
                  </div>
               </div>
             ))}
             <div className="mt-8 bg-gradient-to-r from-emerald-50 to-teal-50 p-6 rounded-2xl border border-emerald-100 text-center">
                <Calendar className="mx-auto text-emerald-600 mb-2" size={32}/>
                <h3 className="font-bold text-emerald-900 mb-1">Schedule Regular Visits</h3>
                <p className="text-xs text-emerald-700 mb-4">Save 20% when you book a monthly package.</p>
                <button className="bg-emerald-600 text-white w-full py-3 rounded-xl font-bold text-sm shadow-lg shadow-emerald-200">View Packages</button>
             </div>
          </div>
        </div>
      )}

      {/* --- PRODUCT DETAIL VIEW (Updated) --- */}
      {view === 'product' && selectedProduct && (
        <div className="bg-white min-h-screen animate-fade-in pb-32 relative z-[60]">
           {/* Navigation & Actions */}
           <div className="p-4 border-b flex items-center justify-between sticky top-0 bg-white z-40 shadow-sm">
              <button onClick={() => setView('home')}><ChevronLeft size={24} className="text-slate-600"/></button>
              <div className="flex gap-4">
                 <button onClick={() => handleShare(selectedProduct)}><Share2 size={24} className="text-slate-600"/></button>
                 <button onClick={() => toggleWishlist(selectedProduct.id)}><Heart size={24} className={wishlist.includes(selectedProduct.id) ? "fill-red-500 text-red-500" : "text-slate-600"}/></button>
              </div>
           </div>

           {/* Image */}
           <div className="h-80 bg-white flex items-center justify-center p-8 border-b border-slate-100">
              <img src={selectedProduct.image} className="max-h-full max-w-full object-contain" alt="Product"/>
           </div>

           {/* Details */}
           <div className="p-5">
              <h1 className="text-2xl font-bold text-slate-800 mb-2 leading-tight">{isRTL ? selectedProduct.nameAr : selectedProduct.nameEn}</h1>
              
              <div className="flex items-center gap-2 mb-4">
                 <div className="flex text-[#F3A847] gap-0.5">{[1,2,3,4,5].map(i => <Star key={i} size={16} fill="currentColor"/>)}</div>
                 <span className="text-slate-500 text-sm font-medium">({selectedProduct.reviews} reviews)</span>
              </div>

              <div className="mb-6 flex items-end gap-3">
                 <span className="text-3xl font-bold text-slate-900">{selectedProduct.price.toFixed(3)} <span className="text-sm align-top">{CURRENCY}</span></span>
                 {selectedProduct.price > 10 && <span className="text-sm text-red-500 font-bold bg-red-50 px-2 py-1 rounded">-10% OFF</span>}
              </div>

              {/* Tabs for Description */}
              <div className="mb-6">
                 <div className="flex border-b border-slate-200 mb-4">
                    <button onClick={() => setActiveTab('desc')} className={`pb-2 pr-4 font-bold text-sm ${activeTab === 'desc' ? 'text-emerald-600 border-b-2 border-emerald-600' : 'text-slate-400'}`}>{t.desc}</button>
                    <button onClick={() => setActiveTab('ing')} className={`pb-2 px-4 font-bold text-sm ${activeTab === 'ing' ? 'text-emerald-600 border-b-2 border-emerald-600' : 'text-slate-400'}`}>{t.ingredients}</button>
                    <button onClick={() => setActiveTab('brand')} className={`pb-2 pl-4 font-bold text-sm ${activeTab === 'brand' ? 'text-emerald-600 border-b-2 border-emerald-600' : 'text-slate-400'}`}>{t.brand}</button>
                 </div>
                 <div className="text-slate-600 text-sm leading-relaxed min-h-[100px]">
                    {activeTab === 'desc' && (selectedProduct.details || "No description available.")}
                    {activeTab === 'ing' && (selectedProduct.ingredients || "Ingredients info not available.")}
                    {activeTab === 'brand' && (selectedProduct.brand || "Brand info coming soon.")}
                 </div>
              </div>

              {/* Quantity */}
              <div className="flex items-center justify-between mb-8 p-4 bg-slate-50 rounded-xl">
                 <span className="font-bold text-slate-700">Quantity</span>
                 <div className="flex items-center gap-4 bg-white px-2 py-1 rounded-lg border border-slate-200">
                    <button onClick={() => setQuantity(Math.max(1, quantity - 1))} className="p-1 text-slate-500"><Minus size={18}/></button>
                    <span className="font-bold w-6 text-center">{quantity}</span>
                    <button onClick={() => setQuantity(quantity + 1)} className="p-1 text-slate-500"><Plus size={18}/></button>
                 </div>
              </div>
           </div>

           {/* Fixed Bottom Action Bar (High Z-Index) */}
           <div className="fixed bottom-0 left-0 w-full bg-white border-t p-4 pb-8 shadow-[0_-5px_20px_rgba(0,0,0,0.1)] z-[70] flex gap-3">
              <button onClick={() => { addToCart(selectedProduct, quantity); }} className="flex-1 bg-[#FFD814] text-slate-900 py-3.5 rounded-full font-bold shadow-md hover:bg-[#F7CA00] flex items-center justify-center gap-2">
                 <ShoppingBasket size={20}/> {t.addToCart}
              </button>
              <button onClick={() => handleBuyNow(selectedProduct)} className="flex-1 bg-[#FFA41C] text-slate-900 py-3.5 rounded-full font-bold shadow-md hover:bg-[#FA8900]">{t.buyNow}</button>
           </div>
        </div>
      )}

      {/* --- CART / CHECKOUT --- */}
      {view === 'cart' && (
        <div className="bg-[#EAEDED] min-h-screen animate-fade-in pb-24">
           {checkoutStep === 0 ? (
             <>
                <div className="bg-white p-4 border-b border-slate-200 mb-2">
                   <h2 className="text-xl font-bold">{t.cart.title} ({cart.length})</h2>
                </div>
                {cart.length === 0 ? (
                  <div className="flex flex-col items-center justify-center p-10 bg-white mx-4 rounded-lg shadow-sm">
                     <ShoppingBag size={64} className="text-slate-200 mb-4"/>
                     <p className="font-bold text-slate-600">{t.cart.empty}</p>
                     <button onClick={() => setView('home')} className="mt-4 text-teal-700 font-bold">Start Shopping</button>
                  </div>
                ) : (
                  <>
                    <div className="space-y-2 px-2 mb-4">
                       {cart.map((item, i) => (
                         <div key={i} className="bg-white p-3 rounded shadow-sm flex gap-3 relative">
                            <img src={item.image} className="w-20 h-20 object-contain" alt=""/>
                            <div className="flex-1">
                               <h4 className="text-sm font-bold line-clamp-2">{isRTL ? item.nameAr : item.nameEn}</h4>
                               <div className="font-bold text-lg text-[#B12704] mt-1">{item.price.toFixed(3)} {CURRENCY}</div>
                               <button onClick={() => removeFromCart(i)} className="border border-slate-300 px-3 py-1 rounded text-xs shadow-sm bg-slate-50 hover:bg-slate-100 mt-2">Delete</button>
                            </div>
                         </div>
                       ))}
                    </div>
                    <div className="bg-white p-4 sticky bottom-16 border-t shadow-[0_-5px_15px_rgba(0,0,0,0.05)] pb-safe">
                       <div className="flex justify-between text-lg font-bold mb-4">
                          <span>{t.cart.total}:</span>
                          <span className="text-[#B12704]">{total.toFixed(3)} {CURRENCY}</span>
                       </div>
                       <button onClick={() => setCheckoutStep(1)} className="w-full bg-[#FFD814] border border-[#FCD200] py-3 rounded-lg font-bold shadow-sm text-slate-900">
                          {t.cart.checkout}
                       </button>
                    </div>
                  </>
                )}
             </>
           ) : (
             <div className="p-4">
                <button onClick={() => setCheckoutStep(prev => prev - 1)} className="flex items-center gap-1 text-slate-500 font-bold text-sm mb-4"><ChevronLeft size={16}/> Back</button>
                <div className="flex items-center justify-between mb-8 px-8">
                   <div className={`w-8 h-8 rounded-full flex items-center justify-center font-bold text-sm ${checkoutStep >= 1 ? 'bg-emerald-600 text-white' : 'bg-slate-200 text-slate-500'}`}>1</div>
                   <div className={`flex-1 h-1 mx-2 ${checkoutStep >= 2 ? 'bg-emerald-600' : 'bg-slate-200'}`}></div>
                   <div className={`w-8 h-8 rounded-full flex items-center justify-center font-bold text-sm ${checkoutStep >= 2 ? 'bg-emerald-600 text-white' : 'bg-slate-200 text-slate-500'}`}>2</div>
                   <div className={`flex-1 h-1 mx-2 ${checkoutStep >= 3 ? 'bg-emerald-600' : 'bg-slate-200'}`}></div>
                   <div className={`w-8 h-8 rounded-full flex items-center justify-center font-bold text-sm ${checkoutStep >= 3 ? 'bg-emerald-600 text-white' : 'bg-slate-200 text-slate-500'}`}>3</div>
                </div>

                {checkoutStep === 1 && (
                   <div className="bg-white p-6 rounded-2xl shadow-sm animate-fade-in">
                      <h3 className="font-bold text-xl mb-4 text-slate-800">Shipping Address</h3>
                      <div className="space-y-4">
                         <div className="p-4 border-2 border-emerald-500 bg-emerald-50 rounded-xl relative cursor-pointer">
                            <div className="absolute top-4 right-4 text-emerald-600"><CheckCircle size={20}/></div>
                            <h4 className="font-bold text-slate-800">Home</h4>
                            <p className="text-sm text-slate-600 mt-1">Flat 402, Bldg 120, Road 345, Manama, Bahrain</p>
                         </div>
                         <button className="w-full py-3 border-2 border-dashed border-slate-300 rounded-xl text-slate-500 font-bold flex items-center justify-center gap-2"><Plus size={18}/> Add New Address</button>
                      </div>
                      <button onClick={() => setCheckoutStep(2)} className="w-full bg-slate-900 text-white py-4 rounded-xl font-bold mt-8 shadow-lg">Continue to Payment</button>
                   </div>
                )}

                {checkoutStep === 2 && (
                   <div className="bg-white p-6 rounded-2xl shadow-sm animate-fade-in">
                      <h3 className="font-bold text-xl mb-6 text-slate-800">Payment Method</h3>
                      <div className="space-y-3 mb-8">
                         <div onClick={() => setPaymentMethod('benefit')} className={`p-4 border-2 rounded-xl flex items-center gap-4 cursor-pointer transition-colors ${paymentMethod === 'benefit' ? 'border-[#A41A38] bg-red-50' : 'border-slate-100'}`}>
                            <BenefitPayLogo />
                            <span className="font-bold text-slate-800">BenefitPay</span>
                            {paymentMethod === 'benefit' && <CheckCircle size={20} className="ml-auto text-[#A41A38]"/>}
                         </div>
                         <div onClick={() => setPaymentMethod('card')} className={`p-4 border-2 rounded-xl flex items-center gap-4 cursor-pointer transition-colors ${paymentMethod === 'card' ? 'border-blue-500 bg-blue-50' : 'border-slate-100'}`}>
                            <CreditCard size={28} className="text-blue-600"/>
                            <span className="font-bold text-slate-800">Credit / Debit Card</span>
                            {paymentMethod === 'card' && <CheckCircle size={20} className="ml-auto text-blue-500"/>}
                         </div>
                         <div onClick={() => setPaymentMethod('cod')} className={`p-4 border-2 rounded-xl flex items-center gap-4 cursor-pointer transition-colors ${paymentMethod === 'cod' ? 'border-green-500 bg-green-50' : 'border-slate-100'}`}>
                            <Banknote size={28} className="text-green-600"/>
                            <span className="font-bold text-slate-800">Cash on Delivery</span>
                            {paymentMethod === 'cod' && <CheckCircle size={20} className="ml-auto text-green-500"/>}
                         </div>
                      </div>
                      
                      <div className="bg-slate-50 p-4 rounded-xl mb-6">
                         <div className="flex justify-between mb-2 text-sm text-slate-500"><span>Subtotal</span><span>{subtotal.toFixed(3)} {CURRENCY}</span></div>
                         <div className="flex justify-between mb-2 text-sm text-slate-500"><span>Delivery</span><span>{delivery === 0 ? 'FREE' : delivery.toFixed(3) + ' ' + CURRENCY}</span></div>
                         <div className="flex justify-between font-bold text-lg text-slate-800 pt-2 border-t border-slate-200"><span>Total</span><span>{total.toFixed(3)} {CURRENCY}</span></div>
                      </div>

                      <button onClick={handlePlaceOrder} className="w-full bg-[#FFD814] text-slate-900 py-4 rounded-xl font-bold shadow-lg border border-[#FCD200]">Place Order</button>
                   </div>
                )}

                {checkoutStep === 3 && (
                   <div className="bg-white p-8 rounded-2xl shadow-sm text-center animate-fade-in flex flex-col items-center">
                      <div className="w-20 h-20 bg-green-100 rounded-full flex items-center justify-center mb-6 animate-bounce">
                         <CheckCircle size={40} className="text-green-600"/>
                      </div>
                      <h2 className="text-2xl font-bold text-slate-800 mb-2">Order Confirmed!</h2>
                      <p className="text-slate-500 mb-8">Thank you for shopping with Pawzy. Your order #ORD-8829 is on its way.</p>
                      <button onClick={() => { setCart([]); setCheckoutStep(0); setView('home'); }} className="bg-slate-900 text-white px-8 py-3 rounded-full font-bold shadow-lg">Continue Shopping</button>
                   </div>
                )}
             </div>
           )}
        </div>
      )}

      {/* --- ACCOUNT VIEW --- */}
      {view === 'account' && (
        <div className="bg-white min-h-screen animate-fade-in pb-24">
           {!user ? (
             <div className="p-8 flex flex-col items-center justify-center min-h-[80vh]">
                <AnimatedCatLogo size="large" />
                <h2 className="text-2xl font-bold mt-6 mb-2 text-slate-800">{isRegistering ? t.auth.signupTitle : t.auth.loginTitle}</h2>
                <p className="text-slate-400 text-sm mb-8 text-center">Manage your orders, track packages & more.</p>
                
                <form className="w-full space-y-4 mb-6" onSubmit={handleLogin}>
                   {isRegistering && (
                     <div className="relative">
                        <User className="absolute left-3 top-3.5 text-slate-400" size={20}/>
                        <input type="text" placeholder={t.auth.name} className="w-full bg-slate-50 border border-slate-200 rounded-xl py-3 pl-10 pr-4 outline-none focus:ring-2 focus:ring-emerald-500 transition-all"/>
                     </div>
                   )}
                   <div className="relative">
                      <Mail className="absolute left-3 top-3.5 text-slate-400" size={20}/>
                      <input type="email" placeholder={t.auth.email} className="w-full bg-slate-50 border border-slate-200 rounded-xl py-3 pl-10 pr-4 outline-none focus:ring-2 focus:ring-emerald-500 transition-all"/>
                   </div>
                   <div className="relative">
                      <Lock className="absolute left-3 top-3.5 text-slate-400" size={20}/>
                      <input type="password" placeholder={t.auth.pass} className="w-full bg-slate-50 border border-slate-200 rounded-xl py-3 pl-10 pr-4 outline-none focus:ring-2 focus:ring-emerald-500 transition-all"/>
                   </div>
                   
                   <button type="submit" className="w-full bg-slate-900 text-white py-3.5 rounded-xl font-bold shadow-lg hover:scale-[1.02] transition-transform">
                      {isRegistering ? t.auth.signupBtn : t.auth.loginBtn}
                   </button>
                </form>

                <div className="flex items-center gap-4 w-full mb-6">
                   <div className="h-px bg-slate-100 flex-1"></div>
                   <span className="text-xs text-slate-400 uppercase">Or continue with</span>
                   <div className="h-px bg-slate-100 flex-1"></div>
                </div>

                <div className="w-full mb-8">
                   <button className="flex items-center justify-center gap-2 border border-slate-200 p-3 rounded-xl hover:bg-slate-50 font-bold text-sm text-slate-600 w-full">
                     <img src="https://www.svgrepo.com/show/475656/google-color.svg" className="w-5 h-5" alt="G"/> Google
                   </button>
                </div>

                <button onClick={() => setIsRegistering(!isRegistering)} className="text-emerald-600 font-bold text-sm">
                   {isRegistering ? t.auth.switchLogin : t.auth.switchSignup}
                </button>
             </div>
           ) : (
             <>
               {/* Account Header */}
               <div className="bg-gradient-to-br from-[#232f3e] to-slate-800 p-6 pt-12 text-white mb-6 rounded-b-[2.5rem] shadow-xl relative overflow-hidden">
                  <div className="absolute top-0 right-0 w-32 h-32 bg-white/5 rounded-full -translate-y-1/2 translate-x-1/2"></div>
                  <div className="flex items-center gap-4 relative z-10">
                     <img src={user.photo} className="w-16 h-16 rounded-full border-4 border-white/20" alt="Profile"/>
                     <div>
                        <h2 className="text-xl font-bold">{user.name}</h2>
                        <p className="text-sm opacity-70">{user.email}</p>
                     </div>
                  </div>
               </div>

               {/* Dashboard Grid */}
               <div className="grid grid-cols-2 gap-4 px-4 mb-6">
                  <div onClick={() => setView('orders')} className="bg-white border border-slate-100 p-4 rounded-2xl shadow-sm flex flex-col items-center gap-2 hover:shadow-md transition-shadow cursor-pointer">
                     <div className="w-10 h-10 rounded-full bg-blue-50 text-blue-600 flex items-center justify-center"><Package size={20}/></div>
                     <span className="font-bold text-sm text-slate-700">{t.account.orders}</span>
                  </div>
                  <div onClick={() => setView('wishlist')} className="bg-white border border-slate-100 p-4 rounded-2xl shadow-sm flex flex-col items-center gap-2 hover:shadow-md transition-shadow cursor-pointer">
                     <div className="w-10 h-10 rounded-full bg-red-50 text-red-600 flex items-center justify-center"><Heart size={20}/></div>
                     <span className="font-bold text-sm text-slate-700">{t.account.wishlist}</span>
                  </div>
                  <div onClick={() => setView('addresses')} className="bg-white border border-slate-100 p-4 rounded-2xl shadow-sm flex flex-col items-center gap-2 hover:shadow-md transition-shadow cursor-pointer">
                     <div className="w-10 h-10 rounded-full bg-orange-50 text-orange-600 flex items-center justify-center"><MapPin size={20}/></div>
                     <span className="font-bold text-sm text-slate-700">{t.account.addresses}</span>
                  </div>
                  <div onClick={() => setView('wallet')} className="bg-white border border-slate-100 p-4 rounded-2xl shadow-sm flex flex-col items-center gap-2 hover:shadow-md transition-shadow cursor-pointer">
                     <div className="w-10 h-10 rounded-full bg-purple-50 text-purple-600 flex items-center justify-center"><Wallet size={20}/></div>
                     <span className="font-bold text-sm text-slate-700">Wallet</span>
                  </div>
               </div>

               {/* Menu List */}
               <div className="px-4 space-y-3">
                  <h3 className="font-bold text-slate-800 ml-1">General</h3>
                  <div className="bg-white rounded-2xl border border-slate-100 overflow-hidden">
                     <button onClick={() => { setActiveSettingsPage({title: t.account.editProfile, content: <p>Update your personal details here.</p>}); setView('settings_page'); }} className="w-full p-4 flex items-center gap-4 hover:bg-slate-50 border-b border-slate-50">
                        <Edit2 size={20} className="text-slate-400"/>
                        <span className="font-medium text-slate-700 flex-1 text-left">{t.account.editProfile}</span>
                        <ChevronRight size={16} className="text-slate-300"/>
                     </button>
                     <button onClick={() => { setActiveSettingsPage({title: t.account.settings, content: (
                        <div>
                           <div className="flex justify-between items-center py-3 border-b border-slate-100">
                              <span>Push Notifications</span>
                              <div className="w-10 h-6 bg-green-500 rounded-full relative cursor-pointer"><div className="w-4 h-4 bg-white rounded-full absolute right-1 top-1"></div></div>
                           </div>
                           <div className="flex justify-between items-center py-3">
                              <span>Dark Mode</span>
                              <div className="w-10 h-6 bg-slate-200 rounded-full relative cursor-pointer"><div className="w-4 h-4 bg-white rounded-full absolute left-1 top-1"></div></div>
                           </div>
                        </div>
                     )}); setView('settings_page'); }} className="w-full p-4 flex items-center gap-4 hover:bg-slate-50 border-b border-slate-50">
                        <Settings size={20} className="text-slate-400"/>
                        <span className="font-medium text-slate-700 flex-1 text-left">{t.account.settings}</span>
                        <ChevronRight size={16} className="text-slate-300"/>
                     </button>
                     <button onClick={() => setView('notifications')} className="w-full p-4 flex items-center gap-4 hover:bg-slate-50 border-b border-slate-50">
                        <Bell size={20} className="text-slate-400"/>
                        <span className="font-medium text-slate-700 flex-1 text-left">{t.account.notifications}</span>
                        <ChevronRight size={16} className="text-slate-300"/>
                     </button>
                     <button onClick={() => { setActiveSettingsPage({title: t.account.privacy, content: <p>We value your privacy. All your data is encrypted and stored securely. We do not share your personal information with third parties without your consent.</p>}); setView('settings_page'); }} className="w-full p-4 flex items-center gap-4 hover:bg-slate-50 border-b border-slate-50">
                        <FileText size={20} className="text-slate-400"/>
                        <span className="font-medium text-slate-700 flex-1 text-left">{t.account.privacy}</span>
                        <ChevronRight size={16} className="text-slate-300"/>
                     </button>
                     <button onClick={() => { setActiveSettingsPage({title: t.account.help, content: (
                        <div>
                           <p className="mb-4">Need help? Contact our support team.</p>
                           <button className="flex items-center gap-2 text-emerald-600 font-bold mb-2"><Mail size={18}/> support@pawzy.bh</button>
                           <button className="flex items-center gap-2 text-emerald-600 font-bold"><Phone size={18}/> +973 3300 1234</button>
                        </div>
                     )}); setView('settings_page'); }} className="w-full p-4 flex items-center gap-4 hover:bg-slate-50">
                        <HelpCircle size={20} className="text-slate-400"/>
                        <span className="font-medium text-slate-700 flex-1 text-left">{t.account.help}</span>
                        <ChevronRight size={16} className="text-slate-300"/>
                     </button>
                  </div>
                  
                  <button onClick={() => setUser(null)} className="w-full bg-red-50 text-red-500 p-4 rounded-2xl font-bold flex items-center justify-center gap-2 mt-6">
                     <LogOut size={18}/> {t.logout}
                  </button>
               </div>
             </>
           )}
        </div>
      )}

      {/* --- BOTTOM NAV BAR --- */}
      {/* Hide Bottom Nav on Product Detail Page to allow full screen focus */}
      {view !== 'product' && (
        <div className="fixed bottom-0 w-full bg-white border-t border-slate-200 h-20 flex justify-around items-center z-[100] text-[#232f3e] shadow-[0_-5px_10px_rgba(0,0,0,0.02)] pb-safe">
           <button onClick={() => setView('home')} className={`flex flex-col items-center gap-1 w-16 ${view === 'home' ? 'text-emerald-700' : 'text-slate-400'}`}>
              <Home size={22} strokeWidth={view === 'home' ? 2.5 : 2}/>
              <span className="text-[10px] font-bold">{t.nav.home}</span>
           </button>
           <button onClick={() => setView('services')} className={`flex flex-col items-center gap-1 w-16 ${view === 'services' ? 'text-emerald-700' : 'text-slate-400'}`}>
              <Scissors size={22} strokeWidth={view === 'services' ? 2.5 : 2}/>
              <span className="text-[10px] font-bold">{t.nav.services}</span>
           </button>
           <button onClick={() => setView('cart')} className={`flex flex-col items-center gap-1 w-16 ${view === 'cart' ? 'text-emerald-700' : 'text-slate-400'}`}>
              <div className="relative">
                 <ShoppingBag size={22} strokeWidth={view === 'cart' ? 2.5 : 2}/>
                 {cart.length > 0 && <span className="absolute -top-1 -right-2 bg-[#F3A847] text-[10px] w-4 h-4 rounded-full flex items-center justify-center font-bold text-slate-900">{cart.length}</span>}
              </div>
              <span className="text-[10px] font-bold">{t.nav.cart}</span>
           </button>
           <button onClick={() => setView('account')} className={`flex flex-col items-center gap-1 w-16 ${['account','orders','addresses','settings_page','wallet','notifications','wishlist'].includes(view) ? 'text-emerald-700' : 'text-slate-400'}`}>
              <User size={22} strokeWidth={view === 'account' ? 2.5 : 2}/>
              <span className="text-[10px] font-bold">{t.nav.account}</span>
           </button>
        </div>
      )}
    </div>
  );
}
# Welcome to GitHub Desktop!

This is your README. READMEs are where you can communicate what your project is and how to use it.

Write your name on line 6, save it, and then head back to GitHub Desktop.

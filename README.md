<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>TUB Fit - The Ultimate Bowl</title>
    
    <!-- Google Fonts -->
    <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;500;600;700&display=swap" rel="stylesheet">
    
    <!-- FontAwesome Icons -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    
    <!-- React & ReactDOM (Runs directly in browser) -->
    <script crossorigin src="https://unpkg.com/react@18/umd/react.production.min.js"></script>
    <script crossorigin src="https://unpkg.com/react-dom@18/umd/react-dom.production.min.js"></script>
    
    <!-- Babel (Compiles the React code) -->
    <script src="https://unpkg.com/@babel/standalone/babel.min.js"></script>

    <style>
        body { font-family: 'Poppins', sans-serif; }
    </style>
</head>
<body>
    <div id="root"></div>

    <script type="text/babel">
        const { useState, useEffect } = React;

        // --- DATA & SETTINGS ---
        const WHATSAPP_NUMBER = "919560535741"; 
        const CALL_NUMBER = "+919560535741";
        const EMAIL_ADDRESS = "tubdelhi@outlook.com";

        // ⚠️ IMPORTANT: Change this to your real Hostinger domain! 
        const WEBSITE_URL = "https://tubfit.in"; 

        const menuData = {
          "Muscle Gain": [
            {
              id: "mg1", name: "The Fit Bowl", ingredients: "Chicken + Quinoa + Sauté Veg + Egg + Lemon Juice + Olive Oil + Sesame Seeds",
              calories: 600, protein: 55, price: 249, image: "https://images.unsplash.com/photo-1546069901-ba9599a7e63c?auto=format&fit=crop&q=80&w=600", badges: ["Best Seller", "High Protein"]
            },
            {
              id: "mg2", name: "Grilled Chicken Bowl", ingredients: "Grilled Chicken + Egg + Brown Rice + Fresh Salad + Lemon Juice + Pumpkin Seeds",
              calories: 650, protein: 60, price: 259, image: "https://images.unsplash.com/photo-1512621776951-a57141f2eefd?auto=format&fit=crop&q=80&w=600", badges: ["Extra Protein"]
            },
            {
              id: "mg3", name: "Paneer Power Bowl", ingredients: "Paneer + Tofu + Quinoa + Sauté Veg + Olive Oil + Tomato + Mix Seeds",
              calories: 620, protein: 38, price: 239, image: "https://images.unsplash.com/photo-1543339308-43e59d6b73a6?auto=format&fit=crop&q=80&w=600", badges: ["Vegetarian"]
            }
          ],
          "Fat Loss": [
            {
              id: "fl1", name: "Green Bowl", ingredients: "Lettuce + Cucumber + Broccoli + Chickpea + Lemon & Black Pepper Dressing + Mix Seeds",
              calories: 420, protein: 22, price: 229, image: "https://images.unsplash.com/photo-1511690656952-34342bb7c2f2?auto=format&fit=crop&q=80&w=600", badges: ["Vegan", "Low Calorie"]
            },
            {
              id: "fl2", name: "Lean Chicken Bowl", ingredients: "Chicken + Lettuce + Cucumber + Tomato + Olive Oil + Lemon + Spinach",
              calories: 480, protein: 35, price: 249, image: "https://images.unsplash.com/photo-1604908176997-125f25cc6f3d?auto=format&fit=crop&q=80&w=600", badges: ["Keto Friendly"]
            },
            {
              id: "fl3", name: "Tofu Fiber Bowl", ingredients: "Tofu + Quinoa + Vegetables + Mix Seeds + Lettuce",
              calories: 450, protein: 26, price: 229, image: "https://images.unsplash.com/photo-1540420773420-3366772f4999?auto=format&fit=crop&q=80&w=600", badges: ["Vegan", "High Fiber"]
            }
          ],
          "Bulking": [
            {
              id: "bk1", name: "Bulking Chicken Bowl", ingredients: "Chicken + White Rice + Avocado + Black Beans + Salad + Vegetables + Curd",
              calories: 700, protein: 40, price: 269, image: "https://images.unsplash.com/photo-1551432560-c1153f05b846?auto=format&fit=crop&q=80&w=600", badges: ["Calorie Dense"]
            },
            {
              id: "bk2", name: "Chicken Sweet Potato Bowl", ingredients: "Chicken + Sweet Potato + Brown Rice + Vegetables + Egg + Curd + Almonds + Mix Seeds",
              calories: 750, protein: 45, price: 289, image: "https://images.unsplash.com/photo-1505253716362-afaea1d3d1af?auto=format&fit=crop&q=80&w=600", badges: ["Complex Carbs"]
            },
            {
              id: "bk3", name: "Paneer Bulking Bowl", ingredients: "Paneer + Brown Rice + Chickpea + Vegetables + Soya Chunks + Almonds + Sesame Seeds",
              calories: 720, protein: 38, price: 259, image: "https://images.unsplash.com/photo-1588820875908-1cc022e37452?auto=format&fit=crop&q=80&w=600", badges: ["Vegetarian"]
            }
          ]
        };

        const builderIngredients = {
          goals: [
            { id: 'g1', name: 'Muscle Gain 💪', value: 'Muscle Gain' },
            { id: 'g2', name: 'Fat Loss 🔥', value: 'Fat Loss' },
            { id: 'g3', name: 'Bulking ⚡', value: 'Bulking' },
          ],
          bases: [
            { id: 'b1', name: 'Brown Rice', price: 0, calories: 110, protein: 3, carbs: 23, fats: 1 },
            { id: 'b2', name: 'Quinoa', price: 0, calories: 120, protein: 4, carbs: 21, fats: 2 },
            { id: 'b3', name: 'Fresh Salad', price: 0, calories: 20, protein: 1, carbs: 4, fats: 0 },
          ],
          proteins: [
            { id: 'p1', name: 'Chicken', price: 40, calories: 165, protein: 31, carbs: 0, fats: 3.5 },
            { id: 'p2', name: 'Paneer', price: 30, calories: 296, protein: 18, carbs: 3, fats: 20 },
            { id: 'p3', name: 'Tofu', price: 25, calories: 144, protein: 15, carbs: 3, fats: 8 },
            { id: 'p4', name: 'Egg', price: 20, calories: 155, protein: 13, carbs: 1, fats: 10 },
          ],
          extras: [
            { id: 'e1', name: 'Seeds / Nuts', price: 15, calories: 50, protein: 2, carbs: 2, fats: 4 },
            { id: 'e2', name: 'Broccoli', price: 15, calories: 30, protein: 2, carbs: 6, fats: 0 },
            { id: 'e3', name: 'Sweet Potato', price: 20, calories: 86, protein: 2, carbs: 20, fats: 0 },
            { id: 'e4', name: 'Avocado', price: 40, calories: 160, protein: 2, carbs: 8, fats: 14 },
            { id: 'e5', name: 'Olive Oil', price: 15, calories: 119, protein: 0, carbs: 0, fats: 14 },
          ]
        };

        const orderViaWhatsApp = (itemName, price, isCustom = false, customDetails = null) => {
          let message = `Hi TUB Fit! I'd like to order: \n*${itemName}* (₹${price})\n`;
          if (isCustom && customDetails) {
            message += `\n*My Custom Bowl Details:*\n${customDetails}`;
          }
          const encoded = encodeURIComponent(message);
          window.open(`https://wa.me/${WHATSAPP_NUMBER}?text=${encoded}`, '_blank');
        };

        function App() {
          const [activeMenuTab, setActiveMenuTab] = useState("Muscle Gain");
          
          const BASE_BOWL_PRICE = 199;
          const [buildGoal, setBuildGoal] = useState([]);
          const [buildBase, setBuildBase] = useState([]);
          const [buildProtein, setBuildProtein] = useState([]);
          const [buildExtras, setBuildExtras] = useState([]);

          const toggleSelection = (stateArray, setState, item) => {
            if (stateArray.some(i => i.id === item.id)) {
              setState(stateArray.filter(i => i.id !== item.id));
            } else {
              setState([...stateArray, item]);
            }
          };

          const selectSingle = (stateArray, setState, item) => {
            setState([item]); 
          };

          const calculateCustomTotals = () => {
            const items = [...buildBase, ...buildProtein, ...buildExtras];
            return items.reduce((acc, item) => ({
              price: acc.price + item.price,
              calories: acc.calories + item.calories,
              protein: acc.protein + item.protein,
              carbs: acc.carbs + item.carbs,
              fats: acc.fats + item.fats,
            }), { price: BASE_BOWL_PRICE, calories: 0, protein: 0, carbs: 0, fats: 0 }); 
          };

          const totals = calculateCustomTotals();

          const handleCustomOrder = () => {
            const items = [...buildBase, ...buildProtein, ...buildExtras];
            const itemNames = items.length > 0 ? items.map(i => i.name).join(", ") : "Standard Base Only";
            const goalText = buildGoal && buildGoal.length > 0 ? `Goal: ${buildGoal[0].name}` : "Goal: General Fitness";
            
            const details = `- ${goalText}\n- Ingredients: ${itemNames}\n- Macros: ${totals.calories} kcal | ${totals.protein}g P | ${totals.carbs}g C | ${totals.fats}g F`;
            orderViaWhatsApp("Custom Fitness Bowl", totals.price, true, details);
          };

          return (
            <div className="min-h-screen font-['Poppins',sans-serif] bg-white text-gray-800 selection:bg-green-200 scroll-smooth">
              
              {/* Navigation */}
              <nav className="sticky top-0 z-50 bg-white/80 backdrop-blur-md border-b border-green-100 shadow-sm">
                <div className="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-4 flex justify-between items-center">
                  <div className="flex items-center gap-2 cursor-pointer">
                    <div className="bg-gradient-to-br from-green-500 to-emerald-600 p-2 rounded-xl text-white shadow-md">
                      <i className="fas fa-bowl-food text-2xl"></i>
                    </div>
                    <div>
                      <h1 className="font-bold text-xl leading-tight text-gray-900 tracking-tight">TUB Fit</h1>
                      <p className="text-[10px] uppercase font-semibold text-emerald-600 tracking-widest">The Ultimate Bowl</p>
                    </div>
                  </div>
                  <div className="hidden md:flex gap-4">
                    <a href="#menu" className="bg-gray-100 hover:bg-gray-200 text-gray-800 px-5 py-2 rounded-full text-sm font-medium transition-colors">Menu</a>
                    <a href="#about" className="bg-gray-100 hover:bg-gray-200 text-gray-800 px-5 py-2 rounded-full text-sm font-medium transition-colors">About Us</a>
                  </div>
                  <a href={`https://wa.me/${WHATSAPP_NUMBER}`} target="_blank" rel="noreferrer" className="flex items-center gap-2 bg-[#25D366] hover:bg-[#1ebd5a] text-white px-5 py-2 rounded-full text-sm font-medium transition-all shadow-lg shadow-green-500/30">
                    <i className="fab fa-whatsapp text-lg"></i>
                    <span className="hidden sm:inline">Order Now</span>
                  </a>
                </div>
              </nav>

              {/* Hero Section */}
              <section className="relative overflow-hidden bg-gradient-to-br from-[#EAF7E4] to-[#DFF5D3] py-16 md:py-24">
                <div className="absolute top-0 right-0 -mt-20 -mr-20 w-80 h-80 bg-green-300 rounded-full mix-blend-multiply filter blur-3xl opacity-30"></div>
                <div className="absolute bottom-0 left-0 -mb-20 -ml-20 w-72 h-72 bg-emerald-300 rounded-full mix-blend-multiply filter blur-3xl opacity-30"></div>
                
                <div className="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10 flex flex-col md:flex-row items-center gap-12">
                  <div className="flex-1 text-center md:text-left">
                    <span className="inline-flex items-center gap-1.5 px-3 py-1 rounded-full bg-green-100 text-green-700 font-semibold text-xs tracking-wide uppercase mb-6 border border-green-200">
                      <i className="fas fa-bullseye text-sm"></i> Nutrition For Real Results
                    </span>
                    <h2 className="text-4xl md:text-5xl lg:text-6xl font-bold text-gray-900 leading-tight mb-4">
                      Build Your Perfect <br/>
                      <span className="text-transparent bg-clip-text bg-gradient-to-r from-green-600 to-emerald-500">
                        Fitness Bowl 🥗
                      </span>
                    </h2>
                    <p className="text-xl md:text-2xl font-medium text-gray-700 mb-8 max-w-xl mx-auto md:mx-0">
                      Eat Clean. Train Hard.
                    </p>
                    <div className="flex flex-col sm:flex-row items-center gap-4 justify-center md:justify-start">
                      <a href={`https://wa.me/${WHATSAPP_NUMBER}`} target="_blank" rel="noreferrer" className="w-full sm:w-auto px-8 py-4 bg-gray-900 hover:bg-black text-white rounded-full font-semibold text-lg transition-all shadow-xl shadow-gray-900/20 flex items-center justify-center gap-2">
                        <i className="fab fa-whatsapp text-xl text-[#25D366]"></i> Order Now
                      </a>
                      <a href="#builder" className="w-full sm:w-auto px-8 py-4 bg-white/80 hover:bg-white text-gray-900 rounded-full font-semibold text-lg transition-all border border-green-200 backdrop-blur-sm flex items-center justify-center gap-2">
                        Build Your Bowl <i className="fas fa-shopping-bag text-lg"></i>
                      </a>
                    </div>
                  </div>
                  
                  <div className="flex-1 relative w-full max-w-lg">
                    <div className="relative rounded-full aspect-square overflow-hidden shadow-2xl ring-8 ring-white/50 bg-white">
                      <img src="https://images.unsplash.com/photo-1512621776951-a57141f2eefd?auto=format&fit=crop&q=80&w=800" alt="Premium Fitness Bowl Top View" className="w-full h-full object-cover" />
                    </div>
                    {/* Floating Badges */}
                    <div className="absolute top-8 -left-4 bg-white p-3 rounded-2xl shadow-xl flex items-center gap-3 animate-bounce" style={{ animationDuration: '3s' }}>
                      <div className="bg-orange-100 w-10 h-10 flex items-center justify-center rounded-full text-orange-600"><i className="fas fa-fire text-lg"></i></div>
                      <div>
                        <p className="text-xs text-gray-500 font-medium">Calories</p>
                        <p className="font-bold text-gray-900">Custom</p>
                      </div>
                    </div>
                    <div className="absolute bottom-12 -right-4 bg-white p-3 rounded-2xl shadow-xl flex items-center gap-3 animate-bounce" style={{ animationDuration: '4s', animationDelay: '1s' }}>
                      <div className="bg-blue-100 w-10 h-10 flex items-center justify-center rounded-full text-blue-600"><i className="fas fa-dumbbell text-lg"></i></div>
                      <div>
                        <p className="text-xs text-gray-500 font-medium">Protein</p>
                        <p className="font-bold text-gray-900">Up to 60g+</p>
                      </div>
                    </div>
                  </div>
                </div>
              </section>

              {/* Delivery Banner */}
              <section className="bg-gray-900 text-white py-4 border-b-4 border-green-500">
                <div className="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 flex flex-col sm:flex-row justify-center items-center gap-6 text-sm font-medium">
                  <div className="flex items-center gap-2">
                    <i className="fas fa-map-marker-alt text-green-400 text-lg"></i>
                    <span>Delivering fresh across South Delhi</span>
                  </div>
                </div>
              </section>

              {/* Why TUB Fit Section */}
              <section className="py-16 bg-white">
                <div className="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
                  <div className="text-center mb-12">
                    <h3 className="text-3xl font-bold text-gray-900 mb-4">Why Choose TUB Fit?</h3>
                    <p className="text-gray-500 max-w-2xl mx-auto">Engineered to support your fitness journey with precision macros and amazing taste.</p>
                  </div>
                  
                  <div className="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-8">
                    {[
                      { icon: "fas fa-dumbbell", title: "High Protein Meals 💪", desc: "Packed with premium protein sources for optimal muscle recovery." },
                      { icon: "fas fa-bowl-food", title: "Fresh Ingredients 🥗", desc: "Sourced locally, prepared fresh daily without preservatives." },
                      { icon: "fas fa-bullseye", title: "Balanced Macros ⚖️", desc: "Perfect ratio of complex carbs, healthy fats, and proteins." },
                      { icon: "fas fa-shopping-bag", title: "Fully Customizable Bowls 🪣", desc: "You choose exactly what goes into your bowl, every single time." }
                    ].map((feature, idx) => (
                      <div key={idx} className="bg-green-50/50 border border-green-100 rounded-3xl p-6 text-center hover:-translate-y-1 transition-transform duration-300">
                        <div className="mx-auto w-14 h-14 bg-white rounded-2xl flex items-center justify-center text-green-600 shadow-sm mb-4">
                          <i className={`${feature.icon} text-3xl`}></i>
                        </div>
                        <h4 className="text-lg font-bold text-gray-900 mb-2">{feature.title}</h4>
                        <p className="text-sm text-gray-600 leading-relaxed">{feature.desc}</p>
                      </div>
                    ))}
                  </div>
                </div>
              </section>

              {/* Menu Section */}
              <section id="menu" className="py-20 bg-gray-50">
                <div className="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
                  <div className="text-center mb-12">
                    <h3 className="text-3xl md:text-4xl font-bold text-gray-900 mb-4">Our Premium Menu</h3>
                    <p className="text-gray-500 max-w-2xl mx-auto mb-8">Select a goal and find the perfect bowl designed to help you reach it.</p>
                    
                    <div className="inline-flex bg-white p-1.5 rounded-full shadow-sm border border-gray-200 overflow-x-auto max-w-full">
                      {Object.keys(menuData).map(category => (
                        <button
                          key={category}
                          onClick={() => setActiveMenuTab(category)}
                          className={`whitespace-nowrap px-6 py-2.5 rounded-full text-sm font-semibold transition-all ${
                            activeMenuTab === category 
                            ? 'bg-gray-900 text-white shadow-md' 
                            : 'text-gray-600 hover:text-gray-900 hover:bg-gray-100'
                          }`}
                        >
                          {category === "Muscle Gain" && "💪 "}
                          {category === "Fat Loss" && "🔥 "}
                          {category === "Bulking" && "⚡ "}
                          {category}
                        </button>
                      ))}
                    </div>
                  </div>

                  <div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
                    {menuData[activeMenuTab].map((item) => (
                      <div key={item.id} className="bg-white rounded-3xl overflow-hidden shadow-xl shadow-green-900/5 border border-gray-100 flex flex-col group hover:shadow-2xl hover:shadow-green-900/10 transition-all">
                        <div className="relative h-56 overflow-hidden">
                          <img src={item.image} alt={item.name} className="w-full h-full object-cover group-hover:scale-105 transition-transform duration-500" />
                          <div className="absolute top-4 right-4 bg-white/90 backdrop-blur-sm px-3 py-1 rounded-full font-bold text-gray-900 shadow-sm">
                            ₹{item.price}
                          </div>
                          {item.badges && (
                            <div className="absolute top-4 left-4 flex flex-col gap-2">
                              {item.badges.map(badge => (
                                <span key={badge} className="bg-green-600/95 backdrop-blur-md text-white px-3 py-1.5 rounded-full text-[10px] uppercase font-bold tracking-wider shadow-sm">
                                  {badge}
                                </span>
                              ))}
                            </div>
                          )}
                        </div>
                        
                        <div className="p-6 flex flex-col flex-1">
                          <h4 className="text-xl font-bold text-gray-900 mb-2">{item.name}</h4>
                          <p className="text-sm text-gray-500 mb-6 flex-1 line-clamp-3">
                            <span className="font-semibold text-gray-700">Ingredients:</span> {item.ingredients}
                          </p>
                          
                          <div className="flex items-center gap-2 mb-6">
                            <div className="flex-1 bg-orange-50 text-orange-700 px-3 py-2 rounded-xl text-xs font-semibold flex items-center justify-center gap-1 border border-orange-100">
                              <i className="fas fa-fire"></i> ~{item.calories} kcal
                            </div>
                            <div className="flex-1 bg-blue-50 text-blue-700 px-3 py-2 rounded-xl text-xs font-semibold flex items-center justify-center gap-1 border border-blue-100">
                              <i className="fas fa-dumbbell"></i> ~{item.protein}g P
                            </div>
                          </div>
                          
                          <button onClick={() => orderViaWhatsApp(item.name, item.price)} className="w-full bg-[#25D366] hover:bg-[#1ebd5a] text-white py-3.5 rounded-xl font-semibold transition-colors flex items-center justify-center gap-2 shadow-lg shadow-[#25D366]/20">
                            <i className="fab fa-whatsapp text-lg"></i> Order on WhatsApp
                          </button>
                        </div>
                      </div>
                    ))}
                  </div>
                </div>
              </section>

              {/* Custom Builder Section */}
              <section id="builder" className="py-20 bg-gradient-to-br from-white to-gray-50 border-t border-gray-100">
                <div className="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
                  <div className="text-center mb-12">
                    <h3 className="text-3xl md:text-4xl font-bold text-gray-900 mb-4">Build Your Own Bowl 🛠️</h3>
                    <p className="text-gray-500 max-w-2xl mx-auto">Starting from ₹239. Exactly what you want, nothing you don't. Build your macros layer by layer.</p>
                  </div>

                  <div className="flex flex-col lg:flex-row gap-8">
                    
                    {/* Builder Options */}
                    <div className="flex-1 space-y-6">
                      {[
                        { title: "1. Select Goal", state: buildGoal, setStateFn: setBuildGoal, options: builderIngredients.goals, icon: "fas fa-bullseye", isSingle: true },
                        { title: "2. Choose Base", state: buildBase, setStateFn: setBuildBase, options: builderIngredients.bases, icon: "fas fa-bowl-food", isSingle: false },
                        { title: "3. Choose Protein", state: buildProtein, setStateFn: setBuildProtein, options: builderIngredients.proteins, icon: "fas fa-dumbbell", isSingle: false },
                        { title: "4. Add Extras", state: buildExtras, setStateFn: setBuildExtras, options: builderIngredients.extras, icon: "fas fa-leaf", isSingle: false },
                      ].map((step, idx) => (
                        <div key={idx} className="bg-white p-6 rounded-3xl shadow-sm border border-gray-100">
                          <div className="flex items-center gap-3 mb-4">
                            <div className="bg-green-100 w-8 h-8 flex items-center justify-center text-green-700 rounded-lg">
                              <i className={`${step.icon}`}></i>
                            </div>
                            <h4 className="text-lg font-bold text-gray-900">{step.title}</h4>
                          </div>
                          <div className="grid grid-cols-1 sm:grid-cols-2 gap-3">
                            {step.options.map(opt => {
                              const isSelected = step.state && step.state.some(item => item.id === opt.id);
                              return (
                                <button
                                  key={opt.id}
                                  onClick={() => {
                                    if (step.isSingle) {
                                      selectSingle(step.state, step.setStateFn, opt);
                                    } else {
                                      toggleSelection(step.state, step.setStateFn, opt);
                                    }
                                  }}
                                  className={`p-4 rounded-xl border-2 text-left transition-all ${
                                    isSelected ? 'border-green-500 bg-green-50 shadow-sm' : 'border-gray-100 hover:border-green-200 bg-white hover:bg-gray-50'
                                  }`}
                                >
                                  <div className="flex justify-between items-start mb-1">
                                    <span className={`font-semibold ${isSelected ? 'text-green-800' : 'text-gray-800'}`}>{opt.name}</span>
                                    {isSelected && <i className="fas fa-check-circle text-green-500"></i>}
                                  </div>
                                  {opt.calories !== undefined && (
                                    <div className="text-xs text-gray-500 flex flex-wrap gap-x-2 gap-y-1">
                                      <span className="font-medium text-green-700">{opt.price === 0 ? "Included" : `+₹${opt.price}`}</span>
                                      <span>•</span>
                                      <span>{opt.calories} kcal</span>
                                      <span>•</span>
                                      <span>{opt.protein}g P</span>
                                    </div>
                                  )}
                                </button>
                              )
                            })}
                          </div>
                        </div>
                      ))}
                    </div>

                    {/* Sticky Summary Card */}
                    <div className="lg:w-[380px]">
                      <div className="sticky top-24 bg-gray-900 text-white rounded-3xl p-6 md:p-8 shadow-2xl">
                        <h4 className="text-2xl font-bold mb-6">Your Bowl</h4>
                        
                        <div className="space-y-4 mb-8 min-h-[120px]">
                          <div className="flex justify-between items-center text-sm border-b border-gray-700 pb-2">
                            <span className="text-gray-300 font-medium">TUB Fit Base Bowl</span>
                            <span className="font-semibold text-white">₹{BASE_BOWL_PRICE}</span>
                          </div>
                          
                          {[...buildBase, ...buildProtein, ...buildExtras].map((item, i) => (
                            <div key={i} className="flex justify-between items-center text-sm border-b border-gray-700 pb-2 text-gray-400">
                              <span>+ {item.name}</span>
                              <span>{item.price === 0 ? "Free" : `₹${item.price}`}</span>
                            </div>
                          ))}
                          
                          {[...buildBase, ...buildProtein, ...buildExtras].length === 0 && (
                            <p className="text-gray-500 text-xs italic text-center py-4">Add ingredients to calculate macros and price.</p>
                          )}
                        </div>

                        <div className="bg-gray-800 rounded-2xl p-5 mb-6">
                          <div className="grid grid-cols-2 gap-3">
                            <div className="bg-gray-700/50 p-3 rounded-xl flex flex-col">
                              <span className="text-gray-400 text-xs mb-1">Calories</span>
                              <span className="text-white font-bold">{totals.calories} <span className="text-xs font-normal text-gray-400">kcal</span></span>
                            </div>
                            <div className="bg-gray-700/50 p-3 rounded-xl flex flex-col">
                              <span className="text-gray-400 text-xs mb-1">Protein</span>
                              <span className="text-white font-bold">{totals.protein} <span className="text-xs font-normal text-gray-400">g</span></span>
                            </div>
                            <div className="bg-gray-700/50 p-3 rounded-xl flex flex-col">
                              <span className="text-gray-400 text-xs mb-1">Carbs</span>
                              <span className="text-white font-bold">{totals.carbs} <span className="text-xs font-normal text-gray-400">g</span></span>
                            </div>
                            <div className="bg-gray-700/50 p-3 rounded-xl flex flex-col">
                              <span className="text-gray-400 text-xs mb-1">Fats</span>
                              <span className="text-white font-bold">{totals.fats} <span className="text-xs font-normal text-gray-400">g</span></span>
                            </div>
                          </div>
                        </div>

                        <div className="flex justify-between items-end mb-6">
                          <span className="text-gray-400">Total Amount</span>
                          <span className="text-3xl font-bold text-green-400">₹{totals.price}</span>
                        </div>

                        <button onClick={handleCustomOrder} className="w-full bg-[#25D366] hover:bg-[#1ebd5a] text-white py-4 rounded-xl font-bold text-lg transition-colors flex items-center justify-center gap-2 shadow-lg shadow-[#25D366]/20">
                          <i className="fab fa-whatsapp text-xl"></i> Order Custom Bowl
                        </button>
                      </div>
                    </div>

                  </div>
                </div>
              </section>

              {/* About Us Section */}
              <section id="about" className="py-20 bg-white">
                <div className="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8 text-center">
                  <div className="inline-flex items-center justify-center w-16 h-16 rounded-full bg-green-100 text-green-600 mb-6">
                    <i className="fas fa-bowl-food text-3xl"></i>
                  </div>
                  <h3 className="text-3xl md:text-4xl font-bold text-gray-900 mb-8">About TUB Fit</h3>
                  <div className="space-y-6 text-lg text-gray-600 leading-relaxed max-w-3xl mx-auto">
                    <p>TUB Fit was created with a simple goal — to make healthy eating easy, affordable, and effective for everyone who wants to transform their body.</p>
                    <p>Most gym-goers struggle with consistent nutrition. Either the food is unhealthy, expensive, or not designed for real fitness goals.</p>
                    <p>TUB Fit solves this by offering high-protein, balanced, and customizable meals designed for muscle gain, fat loss, and bulking.</p>
                    <p className="text-2xl font-bold text-gray-900 pt-4">This is not just food.<br/><span className="text-green-600">This is your fitness fuel.</span></p>
                  </div>
                </div>
              </section>

              {/* Order & Contact Section */}
              <section className="py-20 bg-gray-50 border-t border-gray-100">
                 <div className="max-w-4xl mx-auto px-4 text-center">
                    <h3 className="text-3xl font-bold text-gray-900 mb-4">Order your bowl in seconds</h3>
                    <p className="text-gray-500 mb-10">We are ready to fuel your next workout. Connect with us instantly.</p>
                    
                    <div className="flex flex-col sm:flex-row items-center justify-center gap-6">
                      <a href={`https://wa.me/${WHATSAPP_NUMBER}`} target="_blank" rel="noreferrer" className="w-full sm:w-auto px-8 py-5 bg-[#25D366] hover:bg-[#1ebd5a] text-white rounded-2xl font-bold text-lg transition-all shadow-xl shadow-[#25D366]/20 flex items-center justify-center gap-3">
                        <i className="fab fa-whatsapp text-2xl"></i> WhatsApp Us
                      </a>
                      <a href={`tel:${CALL_NUMBER}`} className="w-full sm:w-auto px-8 py-5 bg-gray-900 hover:bg-black text-white rounded-2xl font-bold text-lg transition-all shadow-xl shadow-gray-900/20 flex items-center justify-center gap-3">
                        <i className="fas fa-phone text-2xl"></i> Call Now
                      </a>
                    </div>
                 </div>
              </section>

              {/* QR Code Section */}
              <section className="py-20 bg-gradient-to-br from-[#EAF7E4] to-[#DFF5D3]">
                <div className="max-w-4xl mx-auto px-4 sm:px-6 text-center">
                  <div className="bg-white p-8 md:p-12 rounded-[2.5rem] shadow-2xl flex flex-col md:flex-row items-center gap-8 justify-between border border-green-100">
                    <div className="text-left md:flex-1">
                      <h3 className="text-3xl font-bold text-gray-900 mb-4">Scan to View Menu & Order</h3>
                      <p className="text-gray-600 mb-6">Scan this code to instantly view our full digital menu on your phone.</p>
                      <div className="flex items-center gap-2 text-green-700 font-semibold bg-green-50 w-max px-4 py-2 rounded-full">
                        <i className="fas fa-check-circle text-lg"></i> Direct Access
                      </div>
                    </div>
                    
                    <div className="flex-shrink-0 bg-white p-4 rounded-2xl shadow-inner border border-gray-100 relative">
                       <div className="absolute top-2 left-2 w-4 h-4 border-t-4 border-l-4 border-green-500"></div>
                       <div className="absolute top-2 right-2 w-4 h-4 border-t-4 border-r-4 border-green-500"></div>
                       <div className="absolute bottom-2 left-2 w-4 h-4 border-b-4 border-l-4 border-green-500"></div>
                       <div className="absolute bottom-2 right-2 w-4 h-4 border-b-4 border-r-4 border-green-500"></div>
                       <div className="w-32 h-32 bg-white rounded-lg flex items-center justify-center p-1">
                          <img src={`https://api.qrserver.com/v1/create-qr-code/?size=150x150&data=${encodeURIComponent(WEBSITE_URL + '/#menu')}`} alt="Menu Link QR Code" className="w-full h-full object-contain" />
                       </div>
                       <p className="text-[10px] text-center text-gray-400 mt-2 font-medium">SCAN FOR MENU</p>
                    </div>
                  </div>
                </div>
              </section>

              {/* Final CTA Section */}
              <section className="py-16 bg-white border-b border-gray-100 text-center">
                 <div className="max-w-3xl mx-auto px-4">
                   <h2 className="text-3xl font-bold text-gray-900 mb-6">Want Custom Diet? Build Your Bowl 🥗</h2>
                   <a href="#builder" className="inline-flex items-center gap-2 bg-green-600 hover:bg-green-700 text-white px-8 py-4 rounded-full font-bold text-lg transition-colors shadow-lg shadow-green-600/30">
                      Go to Custom Builder <i className="fas fa-chevron-right text-lg"></i>
                   </a>
                 </div>
              </section>

              {/* Footer */}
              <footer className="bg-gray-900 text-white py-16">
                <div className="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
                  <div className="grid grid-cols-1 md:grid-cols-3 gap-12 mb-12 text-center md:text-left">
                    <div>
                      <h2 className="font-bold text-2xl tracking-tight text-white mb-1">TUB Fit</h2>
                      <p className="text-green-400 text-xs font-semibold uppercase tracking-widest mb-4">The Ultimate Bowl</p>
                      <p className="text-gray-400 text-sm leading-relaxed max-w-sm mx-auto md:mx-0">Fueling your fitness journey with every bite. High protein, unmatched taste. A part of The Unique Bucket (TUB).</p>
                    </div>
                    <div className="flex flex-col gap-3 items-center md:items-start">
                      <h4 className="text-white font-semibold mb-2 text-lg">Quick Links</h4>
                      <a href="#menu" className="text-gray-400 hover:text-green-400 transition-colors">Our Menu</a>
                      <a href="#builder" className="text-gray-400 hover:text-green-400 transition-colors">Build Custom Bowl</a>
                      <a href="#about" className="text-gray-400 hover:text-green-400 transition-colors">About Us</a>
                    </div>
                    <div className="flex flex-col gap-4 items-center md:items-start">
                      <h4 className="text-white font-semibold mb-2 text-lg">Contact Us</h4>
                      <a href={`tel:${CALL_NUMBER}`} className="flex items-center gap-3 text-gray-400 hover:text-white transition-colors">
                        <i className="fas fa-phone text-green-400 text-lg"></i> <span>{CALL_NUMBER}</span>
                      </a>
                      <a href={`https://wa.me/${WHATSAPP_NUMBER}`} target="_blank" rel="noreferrer" className="flex items-center gap-3 text-gray-400 hover:text-white transition-colors">
                        <i className="fab fa-whatsapp text-[#25D366] text-lg"></i> <span>+91 {WHATSAPP_NUMBER.substring(2)}</span>
                      </a>
                      <a href={`mailto:${EMAIL_ADDRESS}`} className="flex items-center gap-3 text-gray-400 hover:text-white transition-colors">
                        <i className="fas fa-envelope text-green-400 text-lg"></i> <span>{EMAIL_ADDRESS}</span>
                      </a>
                      <div className="flex items-center gap-3 text-gray-400">
                        <i className="fas fa-map-marker-alt text-green-400 text-lg"></i> <span>South Delhi</span>
                      </div>
                    </div>
                  </div>
                  <div className="pt-8 border-t border-gray-800 text-center text-sm text-gray-500">
                    © {new Date().getFullYear()} TUB Fit - The Ultimate Bowl. All rights reserved.
                  </div>
                </div>
              </footer>

              {/* Floating WhatsApp Button */}
              <a href={`https://wa.me/${WHATSAPP_NUMBER}`} target="_blank" rel="noreferrer" className="fixed bottom-6 right-6 z-50 bg-[#25D366] text-white p-4 rounded-full shadow-2xl hover:scale-110 transition-transform flex items-center justify-center group" aria-label="Chat on WhatsApp">
                <i className="fab fa-whatsapp text-3xl"></i>
              </a>

            </div>
          );
        }

        const root = ReactDOM.createRoot(document.getElementById('root'));
        root.render(<App />);
    </script>
</body>
</html>

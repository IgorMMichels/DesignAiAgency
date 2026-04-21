<script setup>
import { onMounted, ref } from 'vue'

const mapPins = ref([
  { id: 1, top: '25%', left: '35%', active: false },
  { id: 2, top: '45%', left: '60%', active: true },
  { id: 3, top: '65%', left: '42%', active: false },
])

const testimonials = [
  { id: 1, name: 'Alex Johnson', role: 'Product Manager', review: "This tool has completely transformed how our team collaborates. Tasks are organized intuitively.", rating: 5, avatar: "https://i.pravatar.cc/150?img=11" },
  { id: 2, name: 'Sarah Lee', role: 'Freelance Designer', review: "The layout and speed are unmatched. I finally feel in control of my daily to-dos and projects.", rating: 5, avatar: "https://i.pravatar.cc/150?img=5" },
  { id: 3, name: 'Michael Chen', role: 'Startup Founder', review: "Incredible value. It brought clarity to our product roadmap and helped us hit our milestones early.", rating: 5, avatar: "https://i.pravatar.cc/150?img=12" }
]

const features = [
  { id: 1, title: 'Smart Discovery', desc: 'Find the right local services instantly and effortlessly.', icon: '<svg fill="none" viewBox="0 0 24 24" stroke-width="1.5" stroke="currentColor" class="w-6 h-6"><path stroke-linecap="round" stroke-linejoin="round" d="m21 21-5.197-5.197m0 0A7.5 7.5 0 1 0 5.196 5.196a7.5 7.5 0 0 0 10.607 10.607Z" /></svg>'},
  { id: 2, title: 'Local Map Integration', desc: 'Visualize service providers nearby on an interactive map.', icon: '<svg fill="none" viewBox="0 0 24 24" stroke-width="1.5" stroke="currentColor" class="w-6 h-6"><path stroke-linecap="round" stroke-linejoin="round" d="M15 10.5a3 3 0 1 1-6 0 3 3 0 0 1 6 0Z" /><path stroke-linecap="round" stroke-linejoin="round" d="M19.5 10.5c0 7.142-7.5 11.25-7.5 11.25S4.5 17.642 4.5 10.5a7.5 7.5 0 1 1 15 0Z" /></svg>'},
  { id: 3, title: 'Verified Profiles', desc: 'Trust real reviews and confirmed identity documentation.', icon: '<svg fill="none" viewBox="0 0 24 24" stroke-width="1.5" stroke="currentColor" class="w-6 h-6"><path stroke-linecap="round" stroke-linejoin="round" d="M9 12.75 11.25 15 15 9.75M21 12c0 1.268-.63 2.39-1.593 3.068a3.745 3.745 0 0 1-1.043 3.296 3.745 3.745 0 0 1-3.296 1.043A3.745 3.745 0 0 1 12 21c-1.268 0-2.39-.63-3.068-1.593a3.746 3.746 0 0 1-3.296-1.043 3.745 3.745 0 0 1-1.043-3.296A3.745 3.745 0 0 1 3 12c0-1.268.63-2.39 1.593-3.068a3.745 3.745 0 0 1 1.043-3.296 3.746 3.746 0 0 1 3.296-1.043A3.746 3.746 0 0 1 12 3c1.268 0 2.39.63 3.068 1.593a3.746 3.746 0 0 1 3.296 1.043 3.746 3.746 0 0 1 1.043 3.296A3.745 3.745 0 0 1 21 12Z" /></svg>'},
  { id: 4, title: 'Instant Contact', desc: 'Chat and communicate with providers in real-time.', icon: '<svg fill="none" viewBox="0 0 24 24" stroke-width="1.5" stroke="currentColor" class="w-6 h-6"><path stroke-linecap="round" stroke-linejoin="round" d="M2.25 12.76c0 1.6 1.123 2.994 2.707 3.227 1.068.157 2.148.279 3.238.364.466.037.893.281 1.153.671L12 21l2.652-3.978c.26-.39.687-.634 1.153-.67 1.09-.086 2.17-.208 3.238-.365 1.584-.233 2.707-1.626 2.707-3.228V6.741c0-1.602-1.123-2.995-2.707-3.228A48.394 48.394 0 0 0 12 3c-2.392 0-4.744.175-7.043.513C3.373 3.746 2.25 5.14 2.25 6.741v6.018Z" /></svg>'},
  { id: 5, title: 'Reviews & Trust System', desc: 'Read honest feedback to help you make informed decisions.', icon: '<svg fill="none" viewBox="0 0 24 24" stroke-width="1.5" stroke="currentColor" class="w-6 h-6"><path stroke-linecap="round" stroke-linejoin="round" d="M11.48 3.499a.562.562 0 0 1 1.04 0l2.125 5.111a.563.563 0 0 0 .475.345l5.518.442c.499.04.701.663.321.988l-4.204 3.602a.563.563 0 0 0-.182.557l1.285 5.385a.562.562 0 0 1-.84.61l-4.725-2.885a.562.562 0 0 0-.586 0L6.982 20.54a.562.562 0 0 1-.84-.61l1.285-5.386a.562.562 0 0 0-.182-.557l-4.204-3.602a.562.562 0 0 1 .321-.988l5.518-.442a.563.563 0 0 0 .475-.345L11.48 3.5Z" /></svg>'},
  { id: 6, title: 'Simple Onboarding', desc: 'Get started in minutes with our fast, guided setup process.', icon: '<svg fill="none" viewBox="0 0 24 24" stroke-width="1.5" stroke="currentColor" class="w-6 h-6"><path stroke-linecap="round" stroke-linejoin="round" d="M15 15.975h3m-3 2.025h3m-3 2.025h3M6 14.25v8.25m0-8.25c0-1.242 1.008-2.25 2.25-2.25h9c1.242 0 2.25 1.008 2.25 2.25v8.25m-13.5-3h13.5M6 14.25v-8.25m6-3L6 6m6-3v14.25" /></svg>'}
]
</script>

<template>
  <div class="relative w-full bg-white font-sans text-brand-dark min-h-screen overflow-x-hidden selection:bg-brand-blue selection:text-white">
    
    <!-- Navbar (Sticky, Strong Liquid Glass) -->
    <nav class="fixed top-[30px] left-1/2 -translate-x-1/2 z-50 w-fit flex items-center justify-between gap-6 md:gap-10 px-4 md:px-8 py-3 rounded-[16px] backdrop-blur-[50px] bg-[rgba(255,255,255,0.3)] border-b border-[rgba(0,0,0,0.1)] shadow-[inset_0px_4px_4px_0px_rgba(255,255,255,0.25)] transition-all duration-300">
      <div class="flex items-center gap-2">
        <span class="font-heading font-bold text-xl tracking-tight text-brand-dark">Taskly</span>
      </div>
      <div class="hidden md:flex items-center gap-6 text-sm font-medium text-brand-dark/80">
        <a href="#" class="hover:text-brand-blue transition-colors">Home</a>
        <a href="#features" class="hover:text-brand-blue transition-colors">Features</a>
        <a href="#company" class="hover:text-brand-blue transition-colors">Company</a>
        <a href="#pricing" class="hover:text-brand-blue transition-colors">Pricing</a>
      </div>
      <a href="#" class="group relative flex items-center gap-2 px-5 py-2 rounded-xl bg-white/40 border border-white/60 hover:bg-white/60 transition-all font-medium text-sm shadow-sm backdrop-blur-md">
        Sign Up
        <svg class="w-4 h-4 text-brand-dark group-hover:translate-x-0.5 transition-transform" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2"><path stroke-linecap="round" stroke-linejoin="round" d="M13.5 4.5L21 12m0 0l-7.5 7.5M21 12H3" /></svg>
      </a>
    </nav>

    <!-- Hero Section -->
    <header class="relative w-full flex flex-col justify-center min-h-[90vh] md:min-h-screen max-w-[1600px] mx-auto px-6 md:px-12 lg:px-20 pt-32 pb-20">
      
      <!-- Subtle Layered Gradient Glow -->
      <div class="absolute top-0 left-0 w-full h-[800px] overflow-hidden pointer-events-none z-0">
        <div class="absolute -top-[10%] -left-[10%] w-[500px] h-[500px] bg-[#60B1FF] opacity-30 blur-[80px] rounded-full mix-blend-multiply"></div>
        <div class="absolute top-[20%] left-[10%] w-[400px] h-[400px] bg-[#319AFF] opacity-20 blur-[100px] rounded-full mix-blend-multiply"></div>
      </div>

      <div class="relative z-10 grid grid-cols-1 lg:grid-cols-2 gap-12 lg:gap-8 items-center mt-12 md:mt-0">
        
        <!-- Hero Content (Left) -->
        <div class="flex flex-col items-start text-left max-w-2xl">
          <!-- Social Proof Badge -->
          <div class="flex items-center gap-3 px-4 py-2 rounded-full bg-black/5 border border-black/5 backdrop-blur-sm mb-6 shadow-sm">
            <div class="flex items-center gap-0.5 text-brand-orange">
              <svg v-for="i in 5" :key="i" class="w-4 h-4 fill-current" viewBox="0 0 24 24"><path d="M12 17.27L18.18 21l-1.64-7.03L22 9.24l-7.19-.61L12 2 9.19 8.63 2 9.24l5.46 4.73L5.82 21z"/></svg>
            </div>
            <span class="text-sm font-medium text-brand-dark/80">Rated 4.9/5 by <span class="font-bold text-brand-dark">2700+</span> customers</span>
          </div>

          <!-- Headline -->
          <h1 class="font-heading font-bold text-[56px] md:text-[75px] leading-[1.05] tracking-[-2px] text-brand-dark mb-6">
            Work smarter,<br/> achieve faster
          </h1>

          <!-- Subheadline -->
          <p class="font-sans text-[18px] text-brand-dark/70 tracking-[-1px] max-w-lg mb-10 leading-[1.6]">
            Effortlessly manage your projects, collaborate with your team, and achieve your goals with our intuitive task management tool.
          </p>

          <!-- Primary CTA Button -->
          <button class="group relative flex items-center gap-3 px-8 py-4 rounded-[16px] bg-[rgba(0,132,255,0.8)] backdrop-blur-[2px] text-white font-medium text-lg border border-transparent shadow-[inset_0px_4px_4px_0px_rgba(255,255,255,0.35),0_10px_30px_rgba(0,132,255,0.2)] hover:scale-[1.02] hover:bg-[rgba(0,132,255,0.9)] hover:shadow-[0_15px_40px_rgba(0,132,255,0.3)] transition-all duration-300">
            Get Started Now
            <span class="flex items-center justify-center w-8 h-8 rounded-full bg-white/20 group-hover:bg-white text-white group-hover:text-brand-blue transition-colors">
              <svg class="w-4 h-4 translate-x-[1px]" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2.5"><path stroke-linecap="round" stroke-linejoin="round" d="M13.5 4.5L21 12m0 0l-7.5 7.5M21 12H3" /></svg>
            </span>
          </button>
        </div>

        <!-- The Glassy Orb (Right) -->
        <div class="relative w-full aspect-square flex items-center justify-center translate-x-0 lg:translate-x-12 select-none pointer-events-none">
          <!-- Optional dark backplate to ensure blend screen shows properly on white -->
          <div class="absolute inset-0 bg-[#0A0A0A]/30 rounded-full blur-[100px] pointer-events-none"></div>
          <video 
            autoPlay 
            loop 
            muted 
            playsInline 
            crossorigin="anonymous"
            class="relative z-10 w-full h-full object-cover scale-125 mix-blend-screen"
            style="filter: hue-rotate(-55deg) saturate(250%) brightness(1.2) contrast(1.1); max-width: 800px;"
          >
            <source src="https://future.co/images/homepage/glassy-orb/orb-purple.webm" type="video/webm">
          </video>
        </div>

      </div>

      <!-- Footer Logos (Hero Bottom) -->
      <div class="relative z-10 w-full mt-24 flex flex-col items-center">
        <p class="text-sm font-medium text-brand-dark/40 mb-8 uppercase tracking-wider">Trusted by Top-tier product companies</p>
        <div class="flex flex-wrap justify-center items-center gap-12 md:gap-[100px] opacity-30 grayscale pointer-events-none">
          <svg class="h-8 w-auto mix-blend-multiply" fill="currentColor" viewBox="0 0 100 30"><path d="M10 20h20v-5H10v5zm0-10h20V5H10v5H0v15h10V10z"/></svg>
          <svg class="h-8 w-auto mix-blend-multiply" fill="currentColor" viewBox="0 0 100 30"><circle cx="15" cy="15" r="10"/><rect x="35" y="5" width="40" height="20" rx="5"/></svg>
          <svg class="h-8 w-auto mix-blend-multiply" fill="currentColor" viewBox="0 0 100 30"><path d="M0 15l15-15 15 15-15 15z"/><path d="M40 5h40v20H40z"/></svg>
          <svg class="h-8 w-auto mix-blend-multiply" fill="currentColor" viewBox="0 0 100 30"><rect x="0" y="5" width="20" height="20"/><circle cx="35" cy="15" r="10"/><rect x="55" y="5" width="20" height="20"/></svg>
          <svg class="h-8 w-auto mix-blend-multiply" fill="currentColor" viewBox="0 0 100 30"><path d="M15 0L30 30H0z"/><rect x="40" y="5" width="40" height="20"/></svg>
        </div>
      </div>
    </header>

    <!-- Features Section -->
    <section id="features" class="relative w-full max-w-[1400px] mx-auto px-6 md:px-12 py-24 z-20">
      <!-- Glow -->
      <div class="absolute right-[10%] top-[40%] w-[300px] h-[300px] bg-[#60B1FF] opacity-10 blur-[100px] rounded-full pointer-events-none"></div>

      <div class="text-center mb-16 relative z-10">
        <h2 class="font-heading font-bold text-4xl text-brand-dark mb-4 tracking-[-1px]">Everything you need</h2>
        <p class="font-sans text-brand-dark/60 max-w-2xl mx-auto text-lg leading-relaxed">Discover a suite of tools designed to optimize your workflow and elevate your productivity to new heights.</p>
      </div>

      <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6 relative z-10">
        <div v-for="feature in features" :key="feature.id" class="group relative p-8 rounded-[20px] bg-[rgba(255,255,255,0.2)] backdrop-blur-[30px] border border-black/5 shadow-[inset_0_1px_1px_rgba(255,255,255,0.5),0_10px_30px_rgba(0,0,0,0.03)] hover:scale-[1.02] transition-all duration-300 overflow-hidden cursor-default">
          <div class="absolute inset-0 bg-gradient-to-br from-[#0084FF]/[0.03] to-transparent opacity-0 group-hover:opacity-100 transition-opacity"></div>
          
          <div class="relative w-12 h-12 flex items-center justify-center rounded-[14px] bg-white text-brand-blue shadow-sm mb-6 border border-brand-blue/10" v-html="feature.icon"></div>
          
          <h3 class="font-heading font-bold text-xl text-brand-dark mb-3">{{ feature.title }}</h3>
          <p class="font-sans text-brand-dark/70 leading-relaxed">{{ feature.desc }}</p>
        </div>
      </div>
    </section>

    <!-- How It Works Section -->
    <section class="relative w-full bg-[#FAFAFA] py-32 border-y border-black/5">
      <div class="max-w-[1200px] mx-auto px-6 md:px-12">
        <div class="text-center mb-24">
          <h2 class="font-heading font-bold text-4xl text-brand-dark mb-4 tracking-[-1px]">How it works</h2>
          <p class="font-sans text-brand-dark/60 max-w-2xl mx-auto text-lg">Three simple steps to unlock your team's full potential.</p>
        </div>

        <div class="relative flex flex-col md:flex-row justify-between items-center gap-16 md:gap-0">
          <!-- Connecting Line (Desktop) -->
          <div class="hidden md:block absolute top-[44px] left-[15%] right-[15%] h-[1px] bg-brand-blue/20"></div>
          <!-- Connecting Line (Mobile) -->
          <div class="md:hidden absolute left-[50%] top-10 bottom-10 w-[1px] bg-brand-blue/20 -translate-x-1/2"></div>
          
          <!-- Steps -->
          <div v-for="(step, idx) in ['Discover services near you', 'View profiles and reviews', 'Contact instantly']" :key="idx" class="relative z-10 flex flex-col items-center text-center w-full md:w-1/3 group">
            <div class="w-[88px] h-[88px] rounded-full bg-white flex items-center justify-center shadow-[0_10px_30px_rgba(0,132,255,0.1)] border-4 border-[#FAFAFA] mb-8 relative group-hover:scale-110 transition-transform duration-500">
              <div class="absolute inset-0 rounded-full bg-brand-blue/10 blur-xl group-hover:bg-brand-blue/20 transition-colors"></div>
              <span class="font-heading font-bold text-2xl text-brand-blue relative z-10">0{{ idx + 1 }}</span>
            </div>
            <h3 class="font-heading font-bold text-2xl text-brand-dark mb-3 tracking-[-0.5px]">{{ step.split(' ')[0] }} {{ step.split(' ')[1] }}</h3>
            <p class="font-sans text-brand-dark/60 px-4 leading-relaxed">{{ step }}. A structured approach to streamline your entire process end to end.</p>
          </div>
        </div>
      </div>
    </section>

    <!-- Interactive Map Preview Section -->
    <section class="relative w-full max-w-[1400px] mx-auto px-6 md:px-12 py-32 overflow-hidden">
      <div class="text-center mb-16 relative z-10">
        <h2 class="font-heading font-bold text-4xl text-brand-dark mb-4 tracking-[-1px]">See who's nearby</h2>
        <p class="font-sans text-brand-dark/60 max-w-xl mx-auto text-lg leading-relaxed">Explore interactive local map integration tailored for precise and instant discovery.</p>
      </div>

      <div class="relative w-full max-w-[1100px] mx-auto aspect-square md:aspect-[21/9] rounded-[32px] bg-white overflow-hidden shadow-[0_20px_50px_rgba(0,0,0,0.06)] border border-black/5 group">
        <!-- Fake Map Background (Grid style) -->
        <div class="absolute inset-0 opacity-[0.03]" style="background-image: radial-gradient(circle at 2px 2px, black 2px, transparent 0); background-size: 40px 40px;"></div>
        
        <!-- Geography abstract blobs -->
        <div class="absolute inset-0 pointer-events-none">
          <div class="absolute top-[20%] left-[10%] w-[30%] h-[40%] bg-blue-50 rounded-[40%] opacity-80 blur-xl"></div>
          <div class="absolute bottom-[10%] right-[10%] w-[40%] h-[50%] bg-[#f8fafc] rounded-[30%] opacity-80 blur-xl"></div>
        </div>

        <!-- Glass Overlay -->
        <div class="absolute inset-0 bg-gradient-to-b from-transparent via-white/20 to-white/60 backdrop-blur-[1px]"></div>

        <!-- Animated Pins -->
        <div v-for="pin in mapPins" :key="pin.id" :style="{ top: pin.top, left: pin.left }" class="absolute w-7 h-7 -translate-x-1/2 -translate-y-1/2 group-hover:scale-110 transition-transform">
          <div class="absolute inset-0 bg-brand-orange rounded-full animate-ping opacity-60"></div>
          <div class="relative flex items-center justify-center w-full h-full bg-brand-blue text-white rounded-full border-2 border-white shadow-md cursor-pointer hover:bg-brand-orange transition-colors">
            <span class="w-2.5 h-2.5 bg-white rounded-full"></span>
          </div>

          <!-- Floating Profile Card -->
          <div class="absolute bottom-[calc(100%+16px)] left-1/2 -translate-x-1/2 w-[220px] p-4 rounded-[16px] bg-white/90 backdrop-blur-xl border border-white shadow-[0_15px_35px_rgba(0,0,0,0.1)] opacity-0 translate-y-4 pointer-events-none transition-all duration-400 group-hover:opacity-100 group-hover:translate-y-0" :class="pin.active ? 'opacity-100 !translate-y-0' : ''">
            <div class="flex items-center gap-3">
              <div class="w-12 h-12 rounded-full bg-slate-200 overflow-hidden shrink-0 shadow-inner">
                <img :src="`https://i.pravatar.cc/100?img=${pin.id + 15}`" alt="Avatar" class="w-full h-full object-cover"/>
              </div>
              <div>
                <p class="text-[15px] font-bold text-brand-dark leading-tight md:mb-1">Pro Member {{ pin.id }}</p>
                <div class="flex text-brand-orange mb-0.5">
                  <svg v-for="i in 5" :key="i" class="w-3 h-3 fill-current" viewBox="0 0 24 24"><path d="M12 17.27L18.18 21l-1.64-7.03L22 9.24l-7.19-.61L12 2 9.19 8.63 2 9.24l5.46 4.73L5.82 21z"/></svg>
                </div>
              </div>
            </div>
            <!-- Bottom arrow pointer -->
            <div class="absolute top-full left-1/2 -translate-x-1/2 border-[8px] border-transparent border-t-white/90 drop-shadow-sm"></div>
          </div>
        </div>
      </div>
    </section>

    <!-- Testimonials Section -->
    <section class="relative w-full py-32 bg-gradient-to-b from-white to-[#f0f7ff] overflow-hidden border-t border-brand-blue/5">
      <!-- Glow -->
      <div class="absolute left-[5%] top-[10%] w-[400px] h-[400px] bg-brand-blue/5 blur-[120px] rounded-full pointer-events-none"></div>

      <div class="max-w-[1400px] mx-auto px-6 md:px-12 relative z-10">
        <h2 class="font-heading font-bold text-4xl text-brand-dark text-center mb-20 tracking-[-1px]">Loved by thousands</h2>
        
        <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
          <div v-for="t in testimonials" :key="t.id" class="flex flex-col p-8 md:p-10 rounded-[28px] bg-white/40 backdrop-blur-[40px] border border-white/80 shadow-[0_20px_40px_rgba(0,0,0,0.03)] hover:-translate-y-2 transition-transform duration-300">
            <div class="flex text-brand-orange mb-8 gap-1">
              <svg v-for="i in t.rating" :key="i" class="w-5 h-5 fill-current" viewBox="0 0 24 24"><path d="M12 17.27L18.18 21l-1.64-7.03L22 9.24l-7.19-.61L12 2 9.19 8.63 2 9.24l5.46 4.73L5.82 21z"/></svg>
            </div>
            <p class="font-sans text-brand-dark/80 text-[17px] mb-10 italic leading-relaxed flex-grow">"{{ t.review }}"</p>
            <div class="flex items-center gap-4 pt-6 border-t border-black/5">
              <img :src="t.avatar" :alt="t.name" class="w-12 h-12 rounded-full border border-black/5 shadow-sm" />
              <div>
                <h4 class="font-heading font-bold text-brand-dark">{{ t.name }}</h4>
                <p class="text-sm font-sans text-brand-dark/60">{{ t.role }}</p>
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- High Conversion CTA Section -->
    <section class="relative w-full max-w-[1200px] mx-auto px-6 md:px-12 py-32 mt-12 mb-24 rounded-[40px] bg-brand-dark text-white overflow-hidden shadow-[0_30px_60px_rgba(0,0,0,0.15)] mx-4 md:mx-auto">
      <!-- Stronger Abstract Glows -->
      <div class="absolute inset-0 overflow-hidden pointer-events-none">
        <div class="absolute top-1/2 left-1/2 -translate-x-1/2 -translate-y-1/2 w-[600px] h-[600px] bg-[#0084FF]/30 blur-[150px] rounded-full mix-blend-screen"></div>
        <div class="absolute -bottom-[20%] -right-[10%] w-[500px] h-[500px] bg-[#FF801E]/15 blur-[120px] rounded-[40%]"></div>
      </div>

      <div class="relative z-10 flex flex-col items-center text-center">
        <h2 class="font-heading font-bold text-4xl md:text-5xl lg:text-6xl tracking-tight mb-8 max-w-3xl leading-[1.1]">Start discovering local services today</h2>
        <p class="font-sans text-white/70 text-lg md:text-[20px] max-w-xl mb-12 leading-relaxed">Join the thousands of smart professionals who have already upgraded their workflow.</p>
        
        <button class="group relative flex items-center gap-3 px-10 py-5 rounded-[20px] bg-[rgba(0,132,255,0.9)] backdrop-blur-[4px] text-white font-bold text-[19px] border border-transparent shadow-[inset_0px_4px_4px_0px_rgba(255,255,255,0.3),0_15px_40px_rgba(0,132,255,0.4)] hover:scale-[1.03] hover:bg-[#1a90ff] transition-all duration-300">
          Get Started Now
          <span class="flex items-center justify-center w-8 h-8 rounded-full bg-white/20 group-hover:bg-white text-white group-hover:text-brand-blue transition-colors">
            <svg class="w-4 h-4 translate-x-[1px]" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2.5"><path stroke-linecap="round" stroke-linejoin="round" d="M13.5 4.5L21 12m0 0l-7.5 7.5M21 12H3" /></svg>
          </span>
        </button>
      </div>
    </section>

    <!-- Footer -->
    <footer class="relative w-full border-t border-black/5 bg-white pt-20 pb-10 mt-auto">
      <div class="max-w-[1400px] mx-auto px-6 md:px-12 flex flex-col md:flex-row justify-between items-start md:items-center gap-12">
        
        <div class="max-w-xs">
          <span class="font-heading font-bold text-2xl tracking-tight text-brand-dark mb-4 block">Taskly</span>
          <p class="text-[15px] font-sans text-brand-dark/50 leading-relaxed">Empowering teams to achieve more with simplified task management and seamless collaboration.</p>
        </div>
        
        <div class="flex flex-wrap md:flex-nowrap gap-12 md:gap-24 text-[15px] text-brand-dark/70 font-medium">
          <div class="flex flex-col gap-5">
            <span class="font-heading font-bold text-brand-dark mb-1">Product</span>
            <a href="#" class="hover:text-brand-blue transition-colors">Features</a>
            <a href="#" class="hover:text-brand-blue transition-colors">Pricing</a>
            <a href="#" class="hover:text-brand-blue transition-colors">Changelog</a>
          </div>
          <div class="flex flex-col gap-5">
            <span class="font-heading font-bold text-brand-dark mb-1">Company</span>
            <a href="#" class="hover:text-brand-blue transition-colors">About</a>
            <a href="#" class="hover:text-brand-blue transition-colors">Careers</a>
            <a href="#" class="hover:text-brand-blue transition-colors">Contact</a>
          </div>
          <div class="flex flex-col gap-5">
            <span class="font-heading font-bold text-brand-dark mb-1">Legal</span>
            <a href="#" class="hover:text-brand-blue transition-colors">Privacy Policy</a>
            <a href="#" class="hover:text-brand-blue transition-colors">Terms of Service</a>
          </div>
        </div>

      </div>
      
      <div class="max-w-[1400px] mx-auto px-6 md:px-12 mt-20 pt-8 border-t border-black/5 flex flex-col-reverse md:flex-row justify-between items-center gap-6">
        <p class="text-sm text-brand-dark/40 font-sans">© 2026 Taskly Inc. All rights reserved.</p>
        <div class="flex gap-5 opacity-40">
          <a href="#" aria-label="Twitter">
            <svg class="w-5 h-5 cursor-pointer hover:text-brand-blue transition-colors" fill="currentColor" viewBox="0 0 24 24"><path d="M24 4.557c-.883.392-1.832.656-2.828.775 1.017-.609 1.798-1.574 2.165-2.724-.951.564-2.005.974-3.127 1.195-.897-.957-2.178-1.555-3.594-1.555-3.179 0-5.515 2.966-4.797 6.045-4.091-.205-7.719-2.165-10.148-5.144-1.29 2.213-.669 5.108 1.523 6.574-.806-.026-1.566-.247-2.229-.616-.054 2.281 1.581 4.415 3.949 4.89-.693.188-1.452.232-2.224.084.626 1.956 2.444 3.379 4.6 3.419-2.07 1.623-4.678 2.348-7.29 2.04 2.179 1.397 4.768 2.212 7.548 2.212 9.142 0 14.307-7.721 13.995-14.646.962-.695 1.797-1.562 2.457-2.549z"/></svg>
          </a>
          <a href="#" aria-label="LinkedIn">
            <svg class="w-5 h-5 cursor-pointer hover:text-brand-blue transition-colors" fill="currentColor" viewBox="0 0 24 24"><path d="M19 0h-14c-2.761 0-5 2.239-5 5v14c0 2.761 2.239 5 5 5h14c2.762 0 5-2.239 5-5v-14c0-2.761-2.238-5-5-5zm-11 19h-3v-11h3v11zm-1.5-12.268c-.966 0-1.75-.79-1.75-1.764s.784-1.764 1.75-1.764 1.75.79 1.75 1.764-.783 1.764-1.75 1.764zm13.5 12.268h-3v-5.604c0-3.368-4-3.113-4 0v5.604h-3v-11h3v1.765c1.396-2.586 7-2.777 7 2.476v6.759z"/></svg>
          </a>
        </div>
      </div>
    </footer>

  </div>
</template>

<style>
/* Fustat and Inter are highly readable */
body {
  font-family: 'Inter', sans-serif;
  color: #0A0A0A;
}

@keyframes fade-in-up {
  0% {
    opacity: 0;
    transform: translateY(20px);
  }
  100% {
    opacity: 1;
    transform: translateY(0);
  }
}

.animate-fade-in-up {
  animation: fade-in-up 0.8s ease-out forwards;
}
</style>

<!DOCTYPE html>
<html lang="en" class="light">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Ekomart - Premium Shoes For Everyone</title>
    
    <!-- Tailwind CSS CDN -->
    <script src="https://cdn.tailwindcss.com"></script>
    
    <!-- Font Awesome for Icons -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">

    <!-- Tailwind Config for Custom Theme -->
    <script>
        tailwind.config = {
            darkMode: 'class',
            theme: {
                extend: {
                    colors: {
                        primary: '#0F172A', /* Luxury Black */
                        secondary: '#F8FAFC', /* Premium White */
                        accent: '#3B82F6', /* Blue Accent */
                    },
                    boxShadow: {
                        'soft': '0 10px 40px -10px rgba(0,0,0,0.08)',
                    }
                }
            }
        }
    </script>

    <style>
        /* Glassmorphism CSS */
        .glass {
            background: rgba(255, 255, 255, 0.7);
            backdrop-filter: blur(12px);
            -webkit-backdrop-filter: blur(12px);
            border-bottom: 1px solid rgba(255, 255, 255, 0.3);
        }
        .dark .glass {
            background: rgba(15, 23, 42, 0.8);
            border-bottom: 1px solid rgba(255, 255, 255, 0.1);
        }
        body {
            transition: background-color 0.3s ease, color 0.3s ease;
            scroll-behavior: smooth;
        }
    </style>
</head>
<body class="bg-secondary text-primary dark:bg-primary dark:text-secondary font-sans antialiased overflow-x-hidden">

    <!-- Navbar -->
    <nav class="fixed w-full z-50 glass shadow-sm py-4 px-4 md:px-6 transition-all duration-300">
        <div class="max-w-7xl mx-auto flex justify-between items-center">
            <!-- Logo -->
            <a href="#" class="text-2xl md:text-3xl font-extrabold tracking-tighter">
                Eko<span class="text-accent">mart.</span>
            </a>
            
            <!-- Desktop Menu -->
            <div class="hidden md:flex gap-8 font-semibold text-sm uppercase tracking-wide">
                <a href="#" class="hover:text-accent transition duration-300">Home</a>
                <a href="#shop" class="hover:text-accent transition duration-300">Shop</a>
                <a href="#categories" class="hover:text-accent transition duration-300">Categories</a>
            </div>

            <!-- Icons (Search, Cart, User, Theme) -->
            <div class="flex items-center gap-4 md:gap-6 text-lg md:text-xl">
                <i class="fa-solid fa-magnifying-glass cursor-pointer hover:text-accent transition"></i>
                
                <div class="relative cursor-pointer hover:text-accent transition" onclick="alert('Cart is empty!')">
                    <i class="fa-solid fa-bag-shopping"></i>
                    <span class="absolute -top-2 -right-2 bg-accent text-white text-[10px] font-bold px-1.5 py-0.5 rounded-full">0</span>
                </div>
                
                <i class="fa-regular fa-user cursor-pointer hover:text-accent transition hidden sm:block"></i>
                
                <!-- Dark Mode Toggle Button -->
                <button onclick="toggleDarkMode()" class="focus:outline-none bg-gray-200 dark:bg-gray-700 w-8 h-8 rounded-full flex items-center justify-center transition hover:scale-110">
                    <i id="theme-icon" class="fa-solid fa-moon text-sm"></i>
                </button>
            </div>
        </div>
    </nav>

    <!-- Hero Section -->
    <section class="relative h-[85vh] flex items-center justify-center overflow-hidden">
        <div class="absolute inset-0 bg-black/40 z-10 dark:bg-black/60"></div>
        <img src="https://images.unsplash.com/photo-1542291026-7eec264c27ff?q=80&w=1080&auto=format&fit=crop" 
             class="absolute inset-0 w-full h-full object-cover" alt="Premium Red Shoe">
        
        <div class="relative z-20 text-center p-6 md:p-12 rounded-3xl max-w-2xl mx-4 mt-10">
            <h1 class="text-4xl md:text-6xl font-black mb-4 text-white drop-shadow-xl leading-tight">
                Premium Shoes <br/> <span class="text-accent">For Everyone</span>
            </h1>
            <p class="text-base md:text-lg text-gray-200 mb-8 font-medium drop-shadow-md">Step into luxury with our minimal, modern, and comfortable shoe collection.</p>
            <a href="#shop" class="bg-accent text-white px-8 py-3.5 rounded-full font-bold hover:bg-blue-600 transition shadow-lg hover:shadow-accent/50 inline-block">
                Explore Collection
            </a>
        </div>
    </section>

    <!-- Trending Products Section -->
    <section id="shop" class="max-w-7xl mx-auto py-16 px-4 md:px-6">
        <div class="text-center mb-10">
            <h2 class="text-3xl md:text-4xl font-extrabold mb-2">Trending Now</h2>
            <p class="text-gray-500 dark:text-gray-400">Discover our most loved premium sneakers</p>
        </div>
        
        <!-- Product Grid -->
        <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-6 md:gap-8">
            
            <!-- Product 1 -->
            <div class="bg-white dark:bg-gray-800 rounded-3xl p-4 shadow-soft cursor-pointer group hover:-translate-y-2 transition duration-300">
                <div class="relative overflow-hidden rounded-2xl mb-4 bg-gray-100 dark:bg-gray-700">
                    <img src="https://images.unsplash.com/photo-1515955656352-a1fa3ffcd111?w=500&q=80" alt="Nike Air" class="w-full h-56 object-cover transform group-hover:scale-110 transition duration-500">
                    <span class="absolute top-3 left-3 bg-primary text-white text-xs font-bold px-3 py-1 rounded-full shadow-md">New</span>
                </div>
                <h3 class="font-bold text-lg">Nike Air Premium V1</h3>
                <p class="text-gray-500 dark:text-gray-400 text-sm mb-4">Running Shoes</p>
                <div class="flex justify-between items-center">
                    <span class="font-extrabold text-xl text-accent">$150</span>
                    <button class="bg-primary dark:bg-white dark:text-primary text-white w-10 h-10 rounded-full hover:bg-accent hover:text-white transition flex items-center justify-center shadow-md" onclick="alert('Added to cart!')">
                        <i class="fa-solid fa-plus"></i>
                    </button>
                </div>
            </div>

            <!-- Product 2 -->
            <div class="bg-white dark:bg-gray-800 rounded-3xl p-4 shadow-soft cursor-pointer group hover:-translate-y-2 transition duration-300">
                <div class="relative overflow-hidden rounded-2xl mb-4 bg-gray-100 dark:bg-gray-700">
                    <img src="https://images.unsplash.com/photo-1608231387042-66d1773070a5?w=500&q=80" alt="Puma Classic" class="w-full h-56 object-cover transform group-hover:scale-110 transition duration-500">
                    <span class="absolute top-3 left-3 bg-red-500 text-white text-xs font-bold px-3 py-1 rounded-full shadow-md">-15%</span>
                </div>
                <h3 class="font-bold text-lg">Puma Classic Black</h3>
                <p class="text-gray-500 dark:text-gray-400 text-sm mb-4">Sneakers</p>
                <div class="flex justify-between items-center">
                    <div class="flex flex-col">
                        <span class="font-extrabold text-xl text-accent">$120</span>
                        <span class="text-xs line-through text-gray-400">$140</span>
                    </div>
                    <button class="bg-primary dark:bg-white dark:text-primary text-white w-10 h-10 rounded-full hover:bg-accent hover:text-white transition flex items-center justify-center shadow-md" onclick="alert('Added to cart!')">
                        <i class="fa-solid fa-plus"></i>
                    </button>
                </div>
            </div>

            <!-- Product 3 -->
            <div class="bg-white dark:bg-gray-800 rounded-3xl p-4 shadow-soft cursor-pointer group hover:-translate-y-2 transition duration-300">
                <div class="relative overflow-hidden rounded-2xl mb-4 bg-gray-100 dark:bg-gray-700">
                    <img src="https://images.unsplash.com/photo-1595950653106-6c9ebd614d3a?w=500&q=80" alt="Adidas Runner" class="w-full h-56 object-cover transform group-hover:scale-110 transition duration-500">
                </div>
                <h3 class="font-bold text-lg">Adidas Runner X</h3>
                <p class="text-gray-500 dark:text-gray-400 text-sm mb-4">Sports Shoes</p>
                <div class="flex justify-between items-center">
                    <span class="font-extrabold text-xl text-accent">$180</span>
                    <button class="bg-primary dark:bg-white dark:text-primary text-white w-10 h-10 rounded-full hover:bg-accent hover:text-white transition flex items-center justify-center shadow-md" onclick="alert('Added to cart!')">
                        <i class="fa-solid fa-plus"></i>
                    </button>
                </div>
            </div>

            <!-- Product 4 -->
            <div class="bg-white dark:bg-gray-800 rounded-3xl p-4 shadow-soft cursor-pointer group hover:-translate-y-2 transition duration-300">
                <div class="relative overflow-hidden rounded-2xl mb-4 bg-gray-100 dark:bg-gray-700">
                    <img src="https://images.unsplash.com/photo-1525966222134-fcfa99b8ae77?w=500&q=80" alt="Vans Casual" class="w-full h-56 object-cover transform group-hover:scale-110 transition duration-500">
                </div>
                <h3 class="font-bold text-lg">Vans Casual Yellow</h3>
                <p class="text-gray-500 dark:text-gray-400 text-sm mb-4">Casual Shoes</p>
                <div class="flex justify-between items-center">
                    <span class="font-extrabold text-xl text-accent">$95</span>
                    <button class="bg-primary dark:bg-white dark:text-primary text-white w-10 h-10 rounded-full hover:bg-accent hover:text-white transition flex items-center justify-center shadow-md" onclick="alert('Added to cart!')">
                        <i class="fa-solid fa-plus"></i>
                    </button>
                </div>
            </div>

        </div>
    </section>

    <!-- Footer -->
    <footer class="bg-gray-50 dark:bg-gray-900 border-t border-gray-200 dark:border-gray-800 py-12 mt-10">
        <div class="max-w-7xl mx-auto px-6 text-center">
            <h2 class="text-3xl font-extrabold tracking-tighter mb-4">Eko<span class="text-accent">mart.</span></h2>
            <p class="text-gray-500 dark:text-gray-400 mb-6 font-medium">Premium Shoes For Everyone. Crafted with ❤️.</p>
            <div class="flex justify-center gap-6 text-2xl mb-8">
                <i class="fa-brands fa-facebook hover:text-accent cursor-pointer transition transform hover:scale-110"></i>
                <i class="fa-brands fa-instagram hover:text-accent cursor-pointer transition transform hover:scale-110"></i>
                <i class="fa-brands fa-twitter hover:text-accent cursor-pointer transition transform hover:scale-110"></i>
            </div>
            <div class="flex justify-center gap-4 text-sm text-gray-500 dark:text-gray-400 mb-4 flex-wrap">
                <a href="#" class="hover:text-accent">Privacy Policy</a>
                <span>|</span>
                <a href="#" class="hover:text-accent">Terms of Service</a>
                <span>|</span>
                <a href="#" class="hover:text-accent">Contact Us</a>
            </div>
            <p class="text-xs text-gray-400">&copy; 2024 Ekomart. All rights reserved.</p>
        </div>
    </footer>

    <!-- JavaScript for Dark Mode & Interactivity -->
    <script>
        function toggleDarkMode() {
            const htmlElement = document.documentElement;
            const themeIcon = document.getElementById('theme-icon');
            
            if (htmlElement.classList.contains('dark')) {
                // Switch to Light Mode
                htmlElement.classList.remove('dark');
                themeIcon.classList.remove('fa-sun', 'text-yellow-400');
                themeIcon.classList.add('fa-moon', 'text-gray-700');
                localStorage.setItem('theme', 'light');
            } else {
                // Switch to Dark Mode
                htmlElement.classList.add('dark');
                themeIcon.classList.remove('fa-moon', 'text-gray-700');
                themeIcon.classList.add('fa-sun', 'text-yellow-400');
                localStorage.setItem('theme', 'dark');
            }
        }

        // Check saved theme on load
        window.onload = function() {
            const savedTheme = localStorage.getItem('theme');
            const themeIcon = document.getElementById('theme-icon');
            if (savedTheme === 'dark') {
                document.documentElement.classList.add('dark');
                themeIcon.classList.remove('fa-moon', 'text-gray-700');
                themeIcon.classList.add('fa-sun', 'text-yellow-400');
            }
        };
    </script>
</body>
</html>

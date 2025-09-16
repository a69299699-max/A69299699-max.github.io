# A69299699-max.github.io[tuition-payment.html](https://github.com/user-attachments/files/22358754/tuition-payment.html)
<!DOCTYPE html>
<html lang="en-AU">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Tuition Fee Payment | Australia</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link href="https://cdn.jsdelivr.net/npm/font-awesome@4.7.0/css/font-awesome.min.css" rel="stylesheet">
    
    <!-- Tailwind 配置 -->
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    colors: {
                        primary: '#1E40AF', // 深蓝色，代表专业和信任
                        secondary: '#F97316', // 橙色，代表活力和行动
                        neutral: {
                            100: '#F3F4F6',
                            200: '#E5E7EB',
                            300: '#D1D5DB',
                            400: '#9CA3AF',
                            500: '#6B7280',
                            600: '#4B5563',
                            700: '#374151',
                            800: '#1F2937',
                            900: '#111827',
                        }
                    },
                    fontFamily: {
                        sans: ['Inter', 'system-ui', 'sans-serif'],
                    },
                }
            }
        }
    </script>
    
    <style type="text/tailwindcss">
        @layer utilities {
            .content-auto {
                content-visibility: auto;
            }
            .card-shadow {
                box-shadow: 0 10px 15px -3px rgba(0, 0, 0, 0.05), 0 4px 6px -2px rgba(0, 0, 0, 0.03);
            }
            .transition-custom {
                transition: all 0.3s ease;
            }
        }
    </style>
</head>
<body class="bg-neutral-100 font-sans text-neutral-800">
    <!-- 顶部导航 -->
    <header class="bg-white shadow-sm sticky top-0 z-50">
        <div class="container mx-auto px-4 py-4 flex justify-between items-center">
            <div class="flex items-center space-x-2">
                <i class="fa fa-graduation-cap text-primary text-2xl"></i>
                <h1 class="text-xl font-bold text-primary">EduPay Australia</h1>
            </div>
            
            <div class="hidden md:flex items-center space-x-6">
                <a href="#" class="text-neutral-600 hover:text-primary transition-custom">Home</a>
                <a href="#" class="text-neutral-600 hover:text-primary transition-custom">How It Works</a>
                <a href="#" class="text-neutral-600 hover:text-primary transition-custom">FAQ</a>
                <a href="#" class="text-neutral-600 hover:text-primary transition-custom">Contact</a>
            </div>
            
            <div class="md:hidden">
                <button id="mobile-menu-button" class="text-neutral-600 hover:text-primary">
                    <i class="fa fa-bars text-xl"></i>
                </button>
            </div>
        </div>
        
        <!-- 移动端菜单 -->
        <div id="mobile-menu" class="hidden md:hidden bg-white border-t border-neutral-200">
            <div class="container mx-auto px-4 py-3 flex flex-col space-y-3">
                <a href="#" class="text-neutral-600 hover:text-primary py-2 transition-custom">Home</a>
                <a href="#" class="text-neutral-600 hover:text-primary py-2 transition-custom">How It Works</a>
                <a href="#" class="text-neutral-600 hover:text-primary py-2 transition-custom">FAQ</a>
                <a href="#" class="text-neutral-600 hover:text-primary py-2 transition-custom">Contact</a>
            </div>
        </div>
    </header>

    <main class="container mx-auto px-4 py-8 md:py-12">
        <!-- 页面标题 -->
        <div class="text-center mb-10">
            <h2 class="text-[clamp(1.8rem,4vw,2.5rem)] font-bold text-neutral-800 mb-3">Tuition Fee Payment</h2>
            <p class="text-neutral-600 max-w-2xl mx-auto">Secure and convenient way to pay your education fees in Australia</p>
        </div>
        
        <div class="max-w-4xl mx-auto">
            <!-- 支付卡片 -->
            <div class="bg-white rounded-xl card-shadow p-6 md:p-8 mb-8">
                <!-- 付款链接导入区域 -->
                <div class="mb-8">
                    <h3 class="text-lg font-semibold mb-4 text-neutral-800">Payment Link Management</h3>
                    <div class="flex flex-col md:flex-row gap-4">
                        <input 
                            type="url" 
                            id="payment-link-input" 
                            placeholder="Enter payment link URL" 
                            class="flex-1 px-4 py-3 border border-neutral-300 rounded-lg focus:ring-2 focus:ring-primary focus:border-primary outline-none transition-custom"
                        >
                        <button 
                            id="add-link-btn" 
                            class="bg-primary hover:bg-primary/90 text-white px-6 py-3 rounded-lg font-medium transition-custom flex items-center justify-center gap-2"
                        >
                            <i class="fa fa-plus"></i>
                            <span>Add Link</span>
                        </button>
                    </div>
                    
                    <!-- 已添加的链接列表 -->
                    <div id="link-list" class="mt-4 space-y-2 max-h-40 overflow-y-auto">
                        <!-- 链接将通过JavaScript动态添加 -->
                        <div class="text-neutral-500 italic text-sm">No payment links added yet</div>
                    </div>
                </div>
                
                <hr class="my-6 border-neutral-200">
                
                <!-- 学生信息 -->
                <div class="mb-8">
                    <h3 class="text-lg font-semibold mb-4 text-neutral-800">Student Information</h3>
                    <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
                        <div>
                            <label for="full-name" class="block text-sm font-medium text-neutral-700 mb-1">Full Name</label>
                            <input type="text" id="full-name" class="w-full px-4 py-2 border border-neutral-300 rounded-lg focus:ring-2 focus:ring-primary focus:border-primary outline-none transition-custom">
                        </div>
                        <div>
                            <label for="student-id" class="block text-sm font-medium text-neutral-700 mb-1">Student ID</label>
                            <input type="text" id="student-id" class="w-full px-4 py-2 border border-neutral-300 rounded-lg focus:ring-2 focus:ring-primary focus:border-primary outline-none transition-custom">
                        </div>
                        <div>
                            <label for="email" class="block text-sm font-medium text-neutral-700 mb-1">Email Address</label>
                            <input type="email" id="email" class="w-full px-4 py-2 border border-neutral-300 rounded-lg focus:ring-2 focus:ring-primary focus:border-primary outline-none transition-custom">
                        </div>
                        <div>
                            <label for="course" class="block text-sm font-medium text-neutral-700 mb-1">Course/Program</label>
                            <input type="text" id="course" class="w-full px-4 py-2 border border-neutral-300 rounded-lg focus:ring-2 focus:ring-primary focus:border-primary outline-none transition-custom">
                        </div>
                    </div>
                </div>
                
                <!-- 付款详情 -->
                <div class="mb-8">
                    <h3 class="text-lg font-semibold mb-4 text-neutral-800">Payment Details</h3>
                    <div class="space-y-4">
                        <div>
                            <label for="amount" class="block text-sm font-medium text-neutral-700 mb-1">Amount (AUD)</label>
                            <div class="relative">
                                <span class="absolute left-3 top-1/2 -translate-y-1/2 text-neutral-500">$</span>
                                <input type="number" id="amount" step="0.01" min="0" class="w-full pl-8 pr-4 py-2 border border-neutral-300 rounded-lg focus:ring-2 focus:ring-primary focus:border-primary outline-none transition-custom">
                            </div>
                        </div>
                        
                        <div>
                            <label for="payment-period" class="block text-sm font-medium text-neutral-700 mb-1">Payment Period</label>
                            <select id="payment-period" class="w-full px-4 py-2 border border-neutral-300 rounded-lg focus:ring-2 focus:ring-primary focus:border-primary outline-none transition-custom">
                                <option value="">Select payment period</option>
                                <option value="semester1">Semester 1</option>
                                <option value="semester2">Semester 2</option>
                                <option value="trimester1">Trimester 1</option>
                                <option value="trimester2">Trimester 2</option>
                                <option value="trimester3">Trimester 3</option>
                                <option value="full-year">Full Year</option>
                                <option value="other">Other</option>
                            </select>
                        </div>
                        
                        <div>
                            <label class="block text-sm font-medium text-neutral-700 mb-1">Select Payment Method</label>
                            <div class="grid grid-cols-1 md:grid-cols-3 gap-3">
                                <div class="border border-neutral-300 rounded-lg p-3 cursor-pointer hover:border-primary transition-custom flex items-center gap-2">
                                    <input type="radio" name="payment-method" id="credit-card" class="text-primary focus:ring-primary">
                                    <label for="credit-card" class="cursor-pointer flex items-center gap-1">
                                        <i class="fa fa-credit-card"></i>
                                        <span>Credit Card</span>
                                    </label>
                                </div>
                                <div class="border border-neutral-300 rounded-lg p-3 cursor-pointer hover:border-primary transition-custom flex items-center gap-2">
                                    <input type="radio" name="payment-method" id="bank-transfer" class="text-primary focus:ring-primary">
                                    <label for="bank-transfer" class="cursor-pointer flex items-center gap-1">
                                        <i class="fa fa-university"></i>
                                        <span>Bank Transfer</span>
                                    </label>
                                </div>
                                <div class="border border-neutral-300 rounded-lg p-3 cursor-pointer hover:border-primary transition-custom flex items-center gap-2">
                                    <input type="radio" name="payment-method" id="other-method" class="text-primary focus:ring-primary">
                                    <label for="other-method" class="cursor-pointer flex items-center gap-1">
                                        <i class="fa fa-ellipsis-h"></i>
                                        <span>Other</span>
                                    </label>
                                </div>
                            </div>
                        </div>
                    </div>
                </div>
                
                <!-- 选择支付链接 -->
                <div class="mb-8" id="selected-link-container" style="display: none;">
                    <div class="bg-neutral-50 p-4 rounded-lg border border-neutral-200">
                        <h4 class="font-medium text-neutral-800 mb-2">Selected Payment Link</h4>
                        <p id="selected-link-display" class="text-sm text-neutral-600 break-all"></p>
                    </div>
                </div>
                
                <!-- 支付按钮 -->
                <div class="flex justify-end">
                    <button 
                        id="pay-now-btn" 
                        class="bg-secondary hover:bg-secondary/90 text-white px-8 py-3 rounded-lg font-medium transition-custom flex items-center gap-2 disabled:opacity-50 disabled:cursor-not-allowed"
                        disabled
                    >
                        <i class="fa fa-lock"></i>
                        <span>Pay Now</span>
                    </button>
                </div>
            </div>
            
            <!-- 安全信息 -->
            <div class="bg-white rounded-xl card-shadow p-6 text-center">
                <div class="flex flex-col md:flex-row items-center justify-center gap-4 md:gap-8">
                    <div class="flex items-center gap-2">
                        <i class="fa fa-shield text-primary text-xl"></i>
                        <span class="text-neutral-700">Secure Payment</span>
                    </div>
                    <div class="flex items-center gap-2">
                        <i class="fa fa-credit-card text-primary text-xl"></i>
                        <span class="text-neutral-700">PCI Compliant</span>
                    </div>
                    <div class="flex items-center gap-2">
                        <i class="fa fa-lock text-primary text-xl"></i>
                        <span class="text-neutral-700">SSL Encrypted</span>
                    </div>
                    <div class="flex items-center gap-2">
                        <i class="fa fa-flag-au text-primary text-xl"></i>
                        <span class="text-neutral-700">Australia Based</span>
                    </div>
                </div>
            </div>
        </div>
    </main>

    <!-- 页脚 -->
    <footer class="bg-neutral-800 text-white py-10 mt-12">
        <div class="container mx-auto px-4">
            <div class="grid grid-cols-1 md:grid-cols-4 gap-8">
                <div>
                    <div class="flex items-center space-x-2 mb-4">
                        <i class="fa fa-graduation-cap text-secondary text-2xl"></i>
                        <h3 class="text-xl font-bold">EduPay Australia</h3>
                    </div>
                    <p class="text-neutral-400 text-sm">Secure and convenient tuition fee payment solutions for students in Australia.</p>
                </div>
                
                <div>
                    <h4 class="font-semibold mb-4">Quick Links</h4>
                    <ul class="space-y-2 text-neutral-400">
                        <li><a href="#" class="hover:text-secondary transition-custom">About Us</a></li>
                        <li><a href="#" class="hover:text-secondary transition-custom">How to Pay</a></li>
                        <li><a href="#" class="hover:text-secondary transition-custom">Refund Policy</a></li>
                        <li><a href="#" class="hover:text-secondary transition-custom">Terms of Service</a></li>
                    </ul>
                </div>
                
                <div>
                    <h4 class="font-semibold mb-4">Support</h4>
                    <ul class="space-y-2 text-neutral-400">
                        <li><a href="#" class="hover:text-secondary transition-custom">FAQs</a></li>
                        <li><a href="#" class="hover:text-secondary transition-custom">Contact Us</a></li>
                        <li><a href="#" class="hover:text-secondary transition-custom">Help Center</a></li>
                        <li><a href="#" class="hover:text-secondary transition-custom">Privacy Policy</a></li>
                    </ul>
                </div>
                
                <div>
                    <h4 class="font-semibold mb-4">Contact</h4>
                    <ul class="space-y-2 text-neutral-400">
                        <li class="flex items-start gap-2">
                            <i class="fa fa-map-marker mt-1"></i>
                            <span>123 Education St, Sydney NSW 2000, Australia</span>
                        </li>
                        <li class="flex items-center gap-2">
                            <i class="fa fa-phone"></i>
                            <span>+61 2 1234 5678</span>
                        </li>
                        <li class="flex items-center gap-2">
                            <i class="fa fa-envelope"></i>
                            <span>support@edupayaustralia.com</span>
                        </li>
                    </ul>
                </div>
            </div>
            
            <hr class="border-neutral-700 my-6">
            
            <div class="flex flex-col md:flex-row justify-between items-center">
                <p class="text-neutral-500 text-sm mb-4 md:mb-0">&copy; 2023 EduPay Australia. All rights reserved.</p>
                <div class="flex gap-4">
                    <a href="#" class="text-neutral-400 hover:text-secondary transition-custom"><i class="fa fa-facebook"></i></a>
                    <a href="#" class="text-neutral-400 hover:text-secondary transition-custom"><i class="fa fa-twitter"></i></a>
                    <a href="#" class="text-neutral-400 hover:text-secondary transition-custom"><i class="fa fa-instagram"></i></a>
                    <a href="#" class="text-neutral-400 hover:text-secondary transition-custom"><i class="fa fa-linkedin"></i></a>
                </div>
            </div>
        </div>
    </footer>

    <!-- 成功提示模态框 -->
    <div id="success-modal" class="fixed inset-0 bg-black/50 flex items-center justify-center z-50 hidden">
        <div class="bg-white rounded-xl p-6 max-w-md w-full mx-4 transform transition-all scale-95 opacity-0" id="modal-content">
            <div class="text-center">
                <div class="w-16 h-16 bg-green-100 rounded-full flex items-center justify-center mx-auto mb-4">
                    <i class="fa fa-check text-green-500 text-2xl"></i>
                </div>
                <h3 class="text-xl font-bold text-neutral-800 mb-2">Payment Initiated</h3>
                <p class="text-neutral-600 mb-6">You will be redirected to the payment gateway shortly.</p>
                <button id="close-modal" class="bg-primary hover:bg-primary/90 text-white px-6 py-2 rounded-lg font-medium transition-custom">
                    OK
                </button>
            </div>
        </div>
    </div>

    <script>
        // 移动菜单切换
        const mobileMenuButton = document.getElementById('mobile-menu-button');
        const mobileMenu = document.getElementById('mobile-menu');
        
        mobileMenuButton.addEventListener('click', () => {
            mobileMenu.classList.toggle('hidden');
        });
        
        // 付款链接管理
        const paymentLinkInput = document.getElementById('payment-link-input');
        const addLinkBtn = document.getElementById('add-link-btn');
        const linkList = document.getElementById('link-list');
        const selectedLinkContainer = document.getElementById('selected-link-container');
        const selectedLinkDisplay = document.getElementById('selected-link-display');
        const payNowBtn = document.getElementById('pay-now-btn');
        let paymentLinks = [];
        let selectedLink = null;
        
        // 添加付款链接
        addLinkBtn.addEventListener('click', () => {
            const link = paymentLinkInput.value.trim();
            if (link && isValidUrl(link)) {
                paymentLinks.push(link);
                renderLinkList();
                paymentLinkInput.value = '';
                // 显示成功添加的提示
                showTemporaryMessage('Link added successfully!', 'green');
            } else if (link) {
                showTemporaryMessage('Please enter a valid URL', 'red');
            }
        });
        
        // 验证URL格式
        function isValidUrl(url) {
            try {
                new URL(url);
                return true;
            } catch (e) {
                return false;
            }
        }
        
        // 渲染链接列表
        function renderLinkList() {
            if (paymentLinks.length === 0) {
                linkList.innerHTML = '<div class="text-neutral-500 italic text-sm">No payment links added yet</div>';
                return;
            }
            
            linkList.innerHTML = '';
            paymentLinks.forEach((link, index) => {
                const linkItem = document.createElement('div');
                linkItem.className = 'flex items-center justify-between bg-neutral-50 p-3 rounded-lg border border-neutral-200';
                
                const linkText = document.createElement('div');
                linkText.className = 'flex-1 mr-2 break-all text-sm';
                linkText.textContent = link;
                
                const linkActions = document.createElement('div');
                linkActions.className = 'flex gap-2';
                
                const selectBtn = document.createElement('button');
                selectBtn.className = `text-sm px-2 py-1 rounded ${selectedLink === index ? 'bg-primary text-white' : 'bg-neutral-200 text-neutral-700 hover:bg-neutral-300'}`;
                selectBtn.textContent = selectedLink === index ? 'Selected' : 'Select';
                selectBtn.addEventListener('click', () => {
                    selectLink(index);
                });
                
                const deleteBtn = document.createElement('button');
                deleteBtn.className = 'text-sm px-2 py-1 rounded bg-red-100 text-red-700 hover:bg-red-200';
                deleteBtn.innerHTML = '<i class="fa fa-trash-o"></i>';
                deleteBtn.addEventListener('click', () => {
                    deleteLink(index);
                });
                
                linkActions.appendChild(selectBtn);
                linkActions.appendChild(deleteBtn);
                linkItem.appendChild(linkText);
                linkItem.appendChild(linkActions);
                linkList.appendChild(linkItem);
            });
        }
        
        // 选择链接
        function selectLink(index) {
            selectedLink = index;
            selectedLinkDisplay.textContent = paymentLinks[index];
            selectedLinkContainer.style.display = 'block';
            payNowBtn.disabled = false;
            renderLinkList();
        }
        
        // 删除链接
        function deleteLink(index) {
            if (selectedLink === index) {
                selectedLink = null;
                selectedLinkContainer.style.display = 'none';
                payNowBtn.disabled = true;
            } else if (selectedLink > index) {
                selectedLink--;
            }
            
            paymentLinks.splice(index, 1);
            renderLinkList();
            showTemporaryMessage('Link removed', 'orange');
        }
        
        // 显示临时消息
        function showTemporaryMessage(text, color) {
            // 检查是否已有消息元素
            let messageEl = document.querySelector('.temp-message');
            if (messageEl) {
                messageEl.remove();
            }
            
            messageEl = document.createElement('div');
            messageEl.className = `temp-message fixed top-4 right-4 px-4 py-2 rounded-lg text-white font-medium z-50 transition-all transform translate-x-full`;
            
            // 设置背景颜色
            switch(color) {
                case 'green':
                    messageEl.classList.add('bg-green-500');
                    break;
                case 'red':
                    messageEl.classList.add('bg-red-500');
                    break;
                case 'orange':
                    messageEl.classList.add('bg-orange-500');
                    break;
                default:
                    messageEl.classList.add('bg-primary');
            }
            
            messageEl.textContent = text;
            document.body.appendChild(messageEl);
            
            // 显示消息
            setTimeout(() => {
                messageEl.classList.remove('translate-x-full');
                messageEl.classList.add('translate-x-0');
            }, 10);
            
            // 3秒后隐藏消息
            setTimeout(() => {
                messageEl.classList.remove('translate-x-0');
                messageEl.classList.add('translate-x-full');
                
                // 完全隐藏后移除元素
                setTimeout(() => {
                    messageEl.remove();
                }, 300);
            }, 3000);
        }
        
        // 支付按钮点击事件
        const successModal = document.getElementById('success-modal');
        const modalContent = document.getElementById('modal-content');
        const closeModal = document.getElementById('close-modal');
        
        payNowBtn.addEventListener('click', () => {
            // 显示模态框
            successModal.classList.remove('hidden');
            // 触发动画
            setTimeout(() => {
                modalContent.classList.remove('scale-95', 'opacity-0');
                modalContent.classList.add('scale-100', 'opacity-100');
            }, 10);
            
            // 模拟2秒后跳转到支付链接
            setTimeout(() => {
                if (selectedLink !== null && paymentLinks[selectedLink]) {
                    window.location.href = paymentLinks[selectedLink];
                }
            }, 2000);
        });
        
        // 关闭模态框
        closeModal.addEventListener('click', () => {
            modalContent.classList.remove('scale-100', 'opacity-100');
            modalContent.classList.add('scale-95', 'opacity-0');
            
            setTimeout(() => {
                successModal.classList.add('hidden');
            }, 300);
        });
        
        // 点击模态框外部关闭
        successModal.addEventListener('click', (e) => {
            if (e.target === successModal) {
                closeModal.click();
            }
        });
        
        // 初始化
        renderLinkList();
    </script>
</body>
</html>

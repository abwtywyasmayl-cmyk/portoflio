<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>منصة الدعم النفسي والاجتماعي</title>
    <!-- Bootstrap CSS -->
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.0/dist/css/bootstrap.min.css" rel="stylesheet">
    <!-- Font Awesome -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        :root {
            --primary-purple: #5d4b8c;
            --secondary-purple: #7c6ba8;
            --light-purple: #a599d1;
            --accent-green: #4caf50;
            --light-green: #a5d6a7;
            --light-gray: #f5f7fa;
            --medium-gray: #e8eaf6;
            --dark-gray: #3e3e3e;
            --white: #ffffff;
            --shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
            --transition: all 0.3s ease;
        }
        
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }
        
        body {
            background-color: var(--light-gray);
            color: var(--dark-gray);
            line-height: 1.6;
        }
        
        .container {
            width: 100%;
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 20px;
        }
        
        /* الهيدر */
        header {
            background: linear-gradient(135deg, var(--primary-purple) 0%, var(--secondary-purple) 100%);
            color: var(--white);
            padding: 1rem 0;
            box-shadow: var(--shadow);
            position: sticky;
            top: 0;
            z-index: 1000;
        }
        
        .header-content {
            display: flex;
            justify-content: space-between;
            align-items: center;
        }
        
        .logo {
            display: flex;
            align-items: center;
            gap: 10px;
        }
        
        .logo i {
            font-size: 2rem;
            color: var(--accent-green);
        }
        
        .logo h1 {
            font-size: 1.8rem;
        }
        
        .logo span {
            color: var(--light-green);
        }
        
        nav ul {
            display: flex;
            list-style: none;
        }
        
        nav ul li {
            margin-right: 1.5rem;
        }
        
        nav ul li:last-child {
            margin-right: 0;
        }
        
        nav ul li a {
            color: var(--white);
            text-decoration: none;
            font-weight: 600;
            transition: var(--transition);
            padding: 0.5rem 1rem;
            border-radius: 4px;
        }
        
        nav ul li a:hover, nav ul li a.active {
            background-color: rgba(255, 255, 255, 0.1);
            color: var(--light-green);
        }
        
        .mobile-menu-btn {
            display: none;
            background: none;
            border: none;
            color: var(--white);
            font-size: 1.5rem;
            cursor: pointer;
        }
        
        /* القسم الرئيسي */
        .hero {
            background: linear-gradient(rgba(93, 75, 140, 0.85), rgba(93, 75, 140, 0.9)), url('https://images.unsplash.com/photo-1573497019940-1c28c88b4f3e?ixlib=rb-4.0.3&auto=format&fit=crop&w=1470&q=80');
            background-size: cover;
            background-position: center;
            color: var(--white);
            padding: 4rem 0;
            text-align: center;
        }
        
        .hero h2 {
            font-size: 2.5rem;
            margin-bottom: 1rem;
        }
        
        .hero p {
            font-size: 1.2rem;
            max-width: 800px;
            margin: 0 auto 2rem;
        }
        
        .btn {
            display: inline-block;
            background-color: var(--accent-green);
            color: var(--white);
            padding: 0.8rem 2rem;
            border-radius: 50px;
            text-decoration: none;
            font-weight: 600;
            transition: var(--transition);
            border: none;
            cursor: pointer;
            font-size: 1rem;
        }
        
        .btn:hover {
            background-color: var(--light-green);
            color: var(--primary-purple);
            transform: translateY(-3px);
            box-shadow: var(--shadow);
        }
        
        /* قسم المقالات */
        .articles-section {
            padding: 4rem 0;
        }
        
        .section-title {
            text-align: center;
            margin-bottom: 3rem;
            color: var(--primary-purple);
            position: relative;
        }
        
        .section-title:after {
            content: '';
            position: absolute;
            width: 100px;
            height: 4px;
            background-color: var(--accent-green);
            bottom: -10px;
            left: 50%;
            transform: translateX(-50%);
        }
        
        /* Accordion معدل */
        .accordion-button {
            background-color: var(--medium-gray);
            color: var(--primary-purple);
            font-weight: 600;
            padding: 1.2rem 1.5rem;
            border: none;
        }
        
        .accordion-button:not(.collapsed) {
            background-color: var(--light-purple);
            color: var(--white);
            box-shadow: none;
        }
        
        .accordion-button:focus {
            border-color: var(--light-purple);
            box-shadow: 0 0 0 0.25rem rgba(165, 153, 209, 0.25);
        }
        
        .accordion-body {
            background-color: var(--white);
            padding: 1.5rem;
            border-left: 3px solid var(--accent-green);
        }
        
        .article-category {
            display: inline-block;
            background-color: var(--light-purple);
            color: var(--white);
            padding: 0.3rem 0.8rem;
            border-radius: 20px;
            font-size: 0.9rem;
            margin-bottom: 0.5rem;
        }
        
        /* قسم الفيديوهات */
        .videos-section {
            background-color: var(--white);
            padding: 4rem 0;
            border-radius: 10px;
            margin: 2rem 0;
            box-shadow: var(--shadow);
        }
        
        .video-container {
            margin-top: 2rem;
        }
        
        .video-card {
            background-color: var(--light-gray);
            border-radius: 10px;
            overflow: hidden;
            box-shadow: var(--shadow);
            transition: var(--transition);
            margin-bottom: 2rem;
        }
        
        .video-card:hover {
            transform: translateY(-5px);
            box-shadow: 0 10px 20px rgba(0, 0, 0, 0.15);
        }
        
        .video-header {
            padding: 1.5rem;
            background-color: var(--primary-purple);
            color: var(--white);
        }
        
        .video-content {
            padding: 1.5rem;
        }
        
        /* أنماط الفيديو */
        video {
            width: 100%;
            border-radius: 8px;
            box-shadow: var(--shadow);
        }
        
        .video-controls {
            display: flex;
            justify-content: center;
            gap: 10px;
            margin-top: 1rem;
        }
        
        .video-controls button {
            background-color: var(--secondary-purple);
            color: white;
            border: none;
            padding: 0.5rem 1rem;
            border-radius: 4px;
            cursor: pointer;
            transition: var(--transition);
        }
        
        .video-controls button:hover {
            background-color: var(--primary-purple);
        }
        
        /* قسم طلب الجلسة */
        .session-section {
            padding: 4rem 0;
        }
        
        .session-container {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 2rem;
            margin-top: 2rem;
        }
        
        .session-form {
            background-color: var(--white);
            padding: 2rem;
            border-radius: 10px;
            box-shadow: var(--shadow);
        }
        
        .form-group {
            margin-bottom: 1.5rem;
        }
        
        .form-group label {
            display: block;
            margin-bottom: 0.5rem;
            font-weight: 600;
        }
        
        .form-control {
            width: 100%;
            padding: 0.8rem;
            border: 1px solid var(--medium-gray);
            border-radius: 4px;
            font-size: 1rem;
        }
        
        .form-control:focus {
            outline: none;
            border-color: var(--light-purple);
            box-shadow: 0 0 0 3px rgba(165, 153, 209, 0.2);
        }
        
        select.form-control {
            cursor: pointer;
        }
        
        .session-info {
            background-color: var(--medium-gray);
            padding: 2rem;
            border-radius: 10px;
        }
        
        .session-info h3 {
            color: var(--primary-purple);
            margin-bottom: 1.5rem;
        }
        
        .info-item {
            margin-bottom: 1.5rem;
            padding-bottom: 1.5rem;
            border-bottom: 1px solid rgba(0, 0, 0, 0.1);
        }
        
        .info-item:last-child {
            border-bottom: none;
        }
        
        /* الرسوم المتحركة */
        .fade-in {
            opacity: 0;
            transform: translateY(20px);
            transition: opacity 0.8s ease, transform 0.8s ease;
        }
        
        .fade-in.visible {
            opacity: 1;
            transform: translateY(0);
        }
        
        .pulse {
            animation: pulse 2s infinite;
        }
        
        @keyframes pulse {
            0% { transform: scale(1); }
            50% { transform: scale(1.05); }
            100% { transform: scale(1); }
        }
        
        /* نصائح سريعة */
        .quick-tips {
            background: linear-gradient(135deg, var(--light-purple) 0%, var(--secondary-purple) 100%);
            color: var(--white);
            padding: 2rem;
            border-radius: 10px;
            margin: 2rem 0;
        }
        
        .tips-container {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(250px, 1fr));
            gap: 1.5rem;
            margin-top: 1.5rem;
        }
        
        .tip-card {
            background-color: rgba(255, 255, 255, 0.1);
            padding: 1.5rem;
            border-radius: 8px;
            transition: var(--transition);
        }
        
        .tip-card:hover {
            background-color: rgba(255, 255, 255, 0.2);
            transform: translateY(-3px);
        }
        
        .tip-icon {
            font-size: 2rem;
            margin-bottom: 1rem;
            color: var(--light-green);
        }
        
        /* الفوتر */
        footer {
            background-color: var(--primary-purple);
            color: var(--white);
            padding: 3rem 0 1.5rem;
            margin-top: 3rem;
        }
        
        .footer-content {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 2rem;
            margin-bottom: 2rem;
        }
        
        .footer-column h3 {
            color: var(--light-green);
            margin-bottom: 1.5rem;
            font-size: 1.2rem;
        }
        
        .footer-column ul {
            list-style: none;
        }
        
        .footer-column ul li {
            margin-bottom: 0.8rem;
        }
        
        .footer-column ul li a {
            color: var(--light-gray);
            text-decoration: none;
            transition: var(--transition);
        }
        
        .footer-column ul li a:hover {
            color: var(--accent-green);
            padding-right: 5px;
        }
        
        .emergency-contact {
            background-color: var(--accent-green);
            padding: 1rem;
            border-radius: 8px;
            text-align: center;
            margin-top: 1rem;
        }
        
        .copyright {
            text-align: center;
            padding-top: 1.5rem;
            border-top: 1px solid rgba(255, 255, 255, 0.1);
            color: #bdc3c7;
            font-size: 0.9rem;
        }
        
        /* التجاوب مع الشاشات الصغيرة */
        @media (max-width: 992px) {
            .hero h2 {
                font-size: 2rem;
            }
            
            .tips-container {
                grid-template-columns: repeat(auto-fill, minmax(200px, 1fr));
            }
        }
        
        @media (max-width: 768px) {
            nav ul {
                display: none;
                position: absolute;
                top: 100%;
                right: 0;
                background-color: var(--primary-purple);
                width: 100%;
                flex-direction: column;
                padding: 1rem 0;
                box-shadow: var(--shadow);
            }
            
            nav ul.show {
                display: flex;
            }
            
            nav ul li {
                margin: 0;
                text-align: center;
            }
            
            nav ul li a {
                display: block;
                padding: 1rem;
            }
            
            .mobile-menu-btn {
                display: block;
            }
            
            .header-content {
                flex-wrap: wrap;
            }
            
            .session-container {
                grid-template-columns: 1fr;
            }
        }
        
        @media (max-width: 480px) {
            .hero h2 {
                font-size: 1.8rem;
            }
            
            .hero p {
                font-size: 1rem;
            }
            
            .section-title {
                font-size: 1.5rem;
            }
            
            .tips-container {
                grid-template-columns: 1fr;
            }
        }
    </style>
</head>
<body>
    <!-- الهيدر -->
    <header>
        <div class="container">
            <div class="header-content">
                <div class="logo">
                    <i class="fas fa-heart"></i>
                    <h1>دعم <span>نفسي</span></h1>
                </div>
                
                <button class="mobile-menu-btn" id="mobileMenuBtn">
                    <i class="fas fa-bars"></i>
                </button>
                
                <nav>
                    <ul id="mainNav">
                        <li><a href="#" class="active">الرئيسية</a></li>
                        <li><a href="#articles">المقالات التوعوية</a></li>
                        <li><a href="#videos">فيديوهات الدعم</a></li>
                        <li><a href="#session">طلب جلسة دعم</a></li>
                    </ul>
                </nav>
            </div>
        </div>
    </header>

    <!-- القسم الرئيسي -->
    <section class="hero">
        <div class="container">
            <h2 class="fade-in">منصة الدعم النفسي والاجتماعي بعد الحرب</h2>
            <p class="fade-in">منصة توعوية تهدف إلى تقديم الدعم النفسي والاجتماعي للأفراد والمجتمعات المتأثرة بالصراعات والنزاعات. نقدم مقالات توعوية، جلسات دعم، وموارد نفسية متخصصة.</p>
            <a href="#session" class="btn pulse">اطلب دعمًا نفسيًا الآن</a>
        </div>
    </section>

    <!-- نصائح سريعة -->
    <section class="quick-tips">
        <div class="container">
            <h3 style="text-align: center; margin-bottom: 1.5rem;"><i class="fas fa-lightbulb"></i> نصائح سريعة للصحة النفسية</h3>
            <div class="tips-container">
                <div class="tip-card fade-in">
                    <div class="tip-icon">
                        <i class="fas fa-brain"></i>
                    </div>
                    <h4>التنفس العميق</h4>
                    <p>خذ 5 دقائق يوميًا للتنفس بعمق، شهيق من الأنف وزفير من الفم</p>
                </div>
                
                <div class="tip-card fade-in">
                    <div class="tip-icon">
                        <i class="fas fa-users"></i>
                    </div>
                    <h4>التواصل الاجتماعي</h4>
                    <p>حافظ على تواصلك مع الأصدقاء والعائلة، الدعم الاجتماعي أساسي</p>
                </div>
                
                <div class="tip-card fade-in">
                    <div class="tip-icon">
                        <i class="fas fa-heartbeat"></i>
                    </div>
                    <h4>النشاط البدني</h4>
                    <p>مارس نشاطًا بدنيًا خفيفًا يوميًا، حتى لو كان مجرد مشي قصير</p>
                </div>
                
                <div class="tip-card fade-in">
                    <div class="tip-icon">
                        <i class="fas fa-moon"></i>
                    </div>
                    <h4>النوم الكافي</h4>
                    <p>احرص على 7-8 ساعات نوم يوميًا، النوم الجيد يساعد في التعافي النفسي</p>
                </div>
            </div>
        </div>
    </section>

    <!-- قسم المقالات التوعوية -->
    <section id="articles" class="articles-section">
        <div class="container">
            <h2 class="section-title">المقالات التوعوية النفسية</h2>
            
            <div class="accordion" id="articlesAccordion">
                <!-- المقال 1 -->
                <div class="accordion-item fade-in">
                    <h2 class="accordion-header" id="headingOne">
                        <button class="accordion-button" type="button" data-bs-toggle="collapse" data-bs-target="#collapseOne" aria-expanded="true" aria-controls="collapseOne">
                            <i class="fas fa-book-open me-2"></i>
                            كيفية التعامل مع القلق بعد الصراعات
                        </button>
                    </h2>
                    <div id="collapseOne" class="accordion-collapse collapse show" aria-labelledby="headingOne" data-bs-parent="#articlesAccordion">
                        <div class="accordion-body">
                            <span class="article-category">الصحة النفسية</span>
                            <h4>فهم القلق وآثاره</h4>
                            <p>القلق هو استجابة طبيعية للتوتر، لكنه قد يصبح مزعجًا بعد التجارب الصعبة. يمكن أن يظهر القلق بعد الحرب في عدة أشكال:</p>
                            <ul>
                                <li>صعوبة في النوم أو الاستمرار فيه</li>
                                <li>تكرر الأفكار والمخاوف</li>
                                <li>سرعة الانفعال والغضب</li>
                                <li>صعوبة في التركيز</li>
                            </ul>
                            <h5>استراتيجيات مواجهة القلق:</h5>
                            <ol>
                                <li>التنفس العميق: مارس تمرين 4-7-8 (شهيق 4 ثوانٍ، احتفاظ 7 ثوانٍ، زفير 8 ثوانٍ)</li>
                                <li>التأمل اليومي: ابدأ بـ5 دقائق يوميًا من التأمل الهادئ</li>
                                <li>النشاط البدني: المشي اليومي يساعد في تقليل هرمونات التوتر</li>
                                <li>كتابة اليوميات: دون مخاوفك وأفكارك لتخفيف حملها النفسي</li>
                            </ol>
                            <p class="mt-3"><strong>ملاحظة:</strong> إذا استمر القلق لأكثر من أسبوعين وأثر على حياتك اليومية، فمن المهم طلب مساعدة متخصص.</p>
                        </div>
                    </div>
                </div>
                
                <!-- المقال 2 -->
                <div class="accordion-item fade-in">
                    <h2 class="accordion-header" id="headingTwo">
                        <button class="accordion-button collapsed" type="button" data-bs-toggle="collapse" data-bs-target="#collapseTwo" aria-expanded="false" aria-controls="collapseTwo">
                            <i class="fas fa-child me-2"></i>
                            دعم الأطفال نفسيًا بعد التجارب الصعبة
                        </button>
                    </h2>
                    <div id="collapseTwo" class="accordion-collapse collapse" aria-labelledby="headingTwo" data-bs-parent="#articlesAccordion">
                        <div class="accordion-body">
                            <span class="article-category">دعم الأطفال</span>
                            <h4>فهم احتياجات الأطفال النفسية</h4>
                            <p>الأطفال أكثر تأثرًا بالصدمات النفسية، وقد تظهر عليهم أعراض مختلفة حسب العمر:</p>
                            
                            <h5>للأطفال الصغار (3-6 سنوات):</h5>
                            <ul>
                                <li>العودة لسلوكيات سابقة (مثل التبول اللاإرادي)</li>
                                <li>الخوف من الانفصال عن الوالدين</li>
                                <li>نوبات الغضب المتكررة</li>
                            </ul>
                            
                            <h5>للأطفال الأكبر (7-12 سنة):</h5>
                            <ul>
                                <li>الشكاوى الجسدية (آلام المعدة، الصداع)</li>
                                <li>تراجع الأداء المدرسي</li>
                                <li>الانسحاب الاجتماعي</li>
                            </ul>
                            
                            <h5>نصائح للتعامل مع الأطفال:</h5>
                            <ol>
                                <li>الاستماع دون إجبار: دع الطفل يتحدث عما يشعر به عندما يكون مستعدًا</li>
                                <li>اللعب العلاجي: استخدم الرسم والألعاب للتعبير عن المشاعر</li>
                                <li>الحفاظ على الروتين: الروتين اليومي يعطي شعورًا بالأمان</li>
                                <li>توفير المعلومات المناسبة للعمر: اشرح الأحداث بطريقة مبسطة ومناسبة</li>
                            </ol>
                        </div>
                    </div>
                </div>
                
                <!-- المقال 3 -->
                <div class="accordion-item fade-in">
                    <h2 class="accordion-header" id="headingThree">
                        <button class="accordion-button collapsed" type="button" data-bs-toggle="collapse" data-bs-target="#collapseThree" aria-expanded="false" aria-controls="collapseThree">
                            <i class="fas fa-hands-helping me-2"></i>
                            بناء المرونة النفسية والتعافي
                        </button>
                    </h2>
                    <div id="collapseThree" class="accordion-collapse collapse" aria-labelledby="headingThree" data-bs-parent="#articlesAccordion">
                        <div class="accordion-body">
                            <span class="article-category">التعافي النفسي</span>
                            <h4>ما هي المرونة النفسية؟</h4>
                            <p>المرونة النفسية هي القدرة على التعافي من الصعوبات والتكيف مع الظروف الجديدة. يمكن تطوير هذه المهارة بخطوات عملية:</p>
                            
                            <h5>مكونات المرونة النفسية:</h5>
                            <ul>
                                <li><strong>تقبل الواقع:</strong> الاعتراف بالمشاعر دون إنكارها</li>
                                <li><strong>الإيمان بالقدرة:</strong> الثقة بإمكانية تجاوز الصعوبات</li>
                                <li><strong>المرونة المعرفية:</strong> القدرة على رؤية الأمور من زوايا مختلفة</li>
                                <li><strong>الدعم الاجتماعي:</strong> وجود شبكة دعم من الأشخاص المقربين</li>
                            </ul>
                            
                            <h5>تمارين لبناء المرونة النفسية:</h5>
                            <ol>
                                <li>تمرين الامتنان: اكتب 3 أشكن تشعر بالامتنان لها كل يوم</li>
                                <li>إعادة الصياغة: حوّل الأفكار السلبية إلى أخرى أكثر واقعية</li>
                                <li>التخيل الإيجابي: تخيل نفسك تتعامل بنجاح مع التحديات</li>
                                <li>ممارسة الرأفة بالذات: عامل نفسك بلطف كما تعامل صديقًا عزيزًا</li>
                            </ol>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- قسم فيديوهات الدعم النفسي -->
    <section id="videos" class="videos-section">
        <div class="container">
            <h2 class="section-title">فيديوهات الدعم النفسي</h2>
            
            <div class="video-container">
                <div class="video-card fade-in">
                    <div class="video-header">
                        <h4><i class="fas fa-play-circle me-2"></i> تمرين الاسترخاء والتنفس العميق</h4>
                        <p>مدة الفيديو: 10 دقائق | المستوى: للمبتدئين</p>
                    </div>
                    <div class="video-content">
                        <div class="media-section">
                            <video id="relaxationVideo" poster="https://images.unsplash.com/photo-1571019613454-1cb2f99b2d8b?ixlib=rb-4.0.3&auto=format&fit=crop&w=800&q=80">
                                <source src="https://sample-videos.com/video123/mp4/720/big_buck_bunny_720p_1mb.mp4" type="video/mp4">
                                متصفحك لا يدعم تشغيل الفيديو.
                            </video>
                            <div class="video-controls">
                                <button onclick="playVideo('relaxationVideo')">
                                    <i class="fas fa-play"></i> تشغيل
                                </button>
                                <button onclick="pauseVideo('relaxationVideo')">
                                    <i class="fas fa-pause"></i> إيقاف
                                </button>
                                <button onclick="restartVideo('relaxationVideo')">
                                    <i class="fas fa-redo"></i> إعادة
                                </button>
                            </div>
                        </div>
                        <div class="video-description mt-3">
                            <h5>وصف الفيديو:</h5>
                            <p>جلسة استرخاء موجهة تساعد في تقليل التوتر والقلق من خلال تمارين التنفس العميق والاسترخاء العضلي التدريجي. مثالي للممارسة اليومية.</p>
                        </div>
                    </div>
                </div>
                
                <div class="video-card fade-in">
                    <div class="video-header">
                        <h4><i class="fas fa-play-circle me-2"></i> تقنيات التأمل للمبتدئين</h4>
                        <p>مدة الفيديو: 15 دقائق | المستوى: للمبتدئين</p>
                    </div>
                    <div class="video-content">
                        <div class="media-section">
                            <video id="meditationVideo" poster="https://images.unsplash.com/photo-1544367567-0f2fcb009e0b?ixlib=rb-4.0.3&auto=format&fit=crop&w=800&q=80">
                                <source src="https://sample-videos.com/video123/mp4/720/big_buck_bunny_720p_1mb.mp4" type="video/mp4">
                                متصفحك لا يدعم تشغيل الفيديو.
                            </video>
                            <div class="video-controls">
                                <button onclick="playVideo('meditationVideo')">
                                    <i class="fas fa-play"></i> تشغيل
                                </button>
                                <button onclick="pauseVideo('meditationVideo')">
                                    <i class="fas fa-pause"></i> إيقاف
                                </button>
                                <button onclick="restartVideo('meditationVideo')">
                                    <i class="fas fa-redo"></i> إعادة
                                </button>
                            </div>
                        </div>
                        <div class="video-description mt-3">
                            <h5>وصف الفيديو:</h5>
                            <p>مقدمة شاملة للتأمل للمبتدئين، تشمل أساسيات التأمل، تقنيات التركيز، وكيفية جعل التأمل عادة يومية لتحسين الصحة النفسية.</p>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- قسم طلب جلسة دعم -->
    <section id="session" class="session-section">
        <div class="container">
            <h2 class="section-title">طلب جلسة دعم نفسي</h2>
            
            <div class="session-container">
                <div class="session-form fade-in">
                    <h3 style="color: var(--primary-purple); margin-bottom: 1.5rem;">تقديم طلب جلسة</h3>
                    <form id="sessionRequestForm">
                        <div class="form-group">
                            <label for="sessionName">الاسم الكامل</label>
                            <input type="text" id="sessionName" class="form-control" required>
                        </div>
                        
                        <div class="form-group">
                            <label for="sessionAge">العمر</label>
                            <input type="number" id="sessionAge" class="form-control" min="1" max="100" required>
                        </div>
                        
                        <div class="form-group">
                            <label for="sessionPhone">رقم الهاتف</label>
                            <input type="tel" id="sessionPhone" class="form-control" required>
                        </div>
                        
                        <div class="form-group">
                            <label for="sessionEmail">البريد الإلكتروني</label>
                            <input type="email" id="sessionEmail" class="form-control" required>
                        </div>
                        
                        <div class="form-group">
                            <label for="sessionType">نوع الجلسة المطلوبة</label>
                            <select id="sessionType" class="form-control" required>
                                <option value="">اختر نوع الجلسة</option>
                                <option value="individual">جلسة فردية</option>
                                <option value="family">جلسة عائلية</option>
                                <option value="children">جلسة للأطفال</option>
                                <option value="group">جلسة جماعية</option>
                            </select>
                        </div>
                        
                        <div class="form-group">
                            <label for="sessionConcern">ما الذي ترغب في مناقشته؟</label>
                            <textarea id="sessionConcern" class="form-control" rows="3" required placeholder="اشرح باختصار ما الذي تود التحدث عنه..."></textarea>
                        </div>
                        
                        <div class="form-group">
                            <label for="sessionTime">الوقت المناسب للتواصل</label>
                            <select id="sessionTime" class="form-control" required>
                                <option value="">اختر الوقت المناسب</option>
                                <option value="morning">الصباح (9 ص - 12 ظ)</option>
                                <option value="afternoon">بعد الظهر (1 ظ - 4 م)</option>
                                <option value="evening">المساء (5 م - 8 م)</option>
                            </select>
                        </div>
                        
                        <button type="submit" class="btn" style="width: 100%;">إرسال طلب الجلسة</button>
                    </form>
                </div>
                
                <div class="session-info fade-in">
                    <h3>معلومات عن جلسات الدعم</h3>
                    
                    <div class="info-item">
                        <h5><i class="fas fa-clock text-primary"></i> مدة الجلسة</h5>
                        <p>تستمر الجلسة عادة من 45 إلى 60 دقيقة، ويمكن تخصيصها حسب الاحتياج.</p>
                    </div>
                    
                    <div class="info-item">
                        <h5><i class="fas fa-user-md text-primary"></i> المتخصصون</h5>
                        <p>جميع المستشارين معتمدون وذوو خبرة في التعامل مع الصدمات النفسية بعد الصراعات.</p>
                    </div>
                    
                    <div class="info-item">
                        <h5><i class="fas fa-lock text-primary"></i> الخصوصية</h5>
                        <p>جميع الجلسات سرية تمامًا، ونلتزم بأعلى معايير الخصوصية والأخلاقيات المهنية.</p>
                    </div>
                    
                    <div class="info-item">
                        <h5><i class="fas fa-calendar-check text-primary"></i> التكلفة</h5>
                        <p>الجلسات مجانية تمامًا للأفراد والمجتمعات المتأثرة بالصراعات والنزاعات.</p>
                    </div>
                    
                    <div class="emergency-contact">
                        <h5><i class="fas fa-phone-alt"></i> للطوارئ والحالات الحرجة</h5>
                        <p style="font-size: 1.5rem; font-weight: bold; margin: 0.5rem 0;">123</p>
                        <p>خط مجاني على مدار 24 ساعة</p>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- الفوتر -->
    <footer>
        <div class="container">
            <div class="footer-content">
                <div class="footer-column">
                    <h3>منصة الدعم النفسي والاجتماعي</h3>
                    <p>منصة توعوية تقدم الدعم النفسي والاجتماعي للمتأثرين بالصراعات والنزاعات. نؤمن بأن الصحة النفسية حق للجميع.</p>
                </div>
                
                <div class="footer-column">
                    <h3>روابط سريعة</h3>
                    <ul>
                        <li><a href="#">الرئيسية</a></li>
                        <li><a href="#articles">المقالات التوعوية</a></li>
                        <li><a href="#videos">فيديوهات الدعم</a></li>
                        <li><a href="#session">طلب جلسة دعم</a></li>
                    </ul>
                </div>
                
                <div class="footer-column">
                    <h3>المقالات</h3>
                    <ul>
                        <li><a href="#">كيفية التعامل مع القلق</a></li>
                        <li><a href="#">دعم الأطفال نفسيًا</a></li>
                        <li><a href="#">بناء المرونة النفسية</a></li>
                        <li><a href="#">التعافي من الصدمات</a></li>
                    </ul>
                </div>
                
                <div class="footer-column">
                    <h3>تواصل معنا</h3>
                    <p>البريد الإلكتروني: support@mentalhealth.org</p>
                    <p>الهاتف: +⁦+972 59-231-6278⁩</p>
                    <p>ساعات العمل: الأحد - الخميس 9 صباحًا - 5 مساءً</p>
                    <div style="display: flex; gap: 15px; margin-top: 1rem;">
                        <a href="#" style="color: var(--white); font-size: 1.5rem;"><i class="fab fa-facebook"></i></a>
                        <a href="#" style="color: var(--white); font-size: 1.5rem;"><i class="fab fa-twitter"></i></a>
                        <a href="#" style="color: var(--white); font-size: 1.5rem;"><i class="fab fa-instagram"></i></a>
                        <a href="#" style="color: var(--white); font-size: 1.5rem;"><i class="fab fa-youtube"></i></a>
                    </div>
                </div>
            </div>
            
            <div class="copyright">
                <p>© 2023 منصة الدعم النفسي والاجتماعي. جميع الحقوق محفوظة. | الصحة النفسية مسؤولية مجتمعية</p>
            </div>
        </div>
    </footer>

    <!-- Bootstrap JS -->
    <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.0/dist/js/bootstrap.bundle.min.js"></script>
    
    <script>
        // تنفيذ متطلبات الفكرة من الصورة
        document.addEventListener('DOMContentLoaded', function() {
            // 1. Media Section (<video>) - تم تنفيذها في قسم الفيديوهات
            
            // 2. Accordion (Bootstrap) - تم تنفيذها باستخدام Bootstrap Accordion
            
            // 3. Animation عند عرض المحتوى
            const fadeElements = document.querySelectorAll('.fade-in');
            
            const fadeInOnScroll = function() {
                fadeElements.forEach(element => {
                    const elementTop = element.getBoundingClientRect().top;
                    const elementVisible = 150;
                    
                    if (elementTop < window.innerHeight - elementVisible) {
                        element.classList.add('visible');
                    }
                });
            };
            
            // تشغيل عند التحميل
            fadeInOnScroll();
            
            // تشغيل عند التمرير
            window.addEventListener('scroll', fadeInOnScroll);
            
            // القائمة المتنقلة للهواتف
            const mobileMenuBtn = document.getElementById('mobileMenuBtn');
            const mainNav = document.getElementById('mainNav');
            
            mobileMenuBtn.addEventListener('click', function() {
                mainNav.classList.toggle('show');
            });
            
            // إغلاق القائمة عند النقر على رابط
            const navLinks = document.querySelectorAll('#mainNav a');
            navLinks.forEach(link => {
                link.addEventListener('click', function() {
                    mainNav.classList.remove('show');
                });
            });
            
            // نموذج طلب الجلسة
            const sessionForm = document.getElementById('sessionRequestForm');
            sessionForm.addEventListener('submit', function(e) {
                e.preventDefault();
                
                // في التطبيق الحقيقي، هنا سيتم إرسال البيانات إلى الخادم
                alert('تم استلام طلب جلسة الدعم بنجاح! سنقوم بالتواصل معك في الوقت المحدد خلال 24 ساعة.');
                sessionForm.reset();
            });
            
            // التنقل السلس
            document.querySelectorAll('a[href^="#"]').forEach(anchor => {
                anchor.addEventListener('click', function(e) {
                    e.preventDefault();
                    
                    const targetId = this.getAttribute('href');
                    if (targetId === '#') return;
                    
                    const targetElement = document.querySelector(targetId);
                    if (targetElement) {
                        window.scrollTo({
                            top: targetElement.offsetTop - 80,
                            behavior: 'smooth'
                        });
                    }
                });
            });
            
            // تأثير التمرير على الهيدر
            window.addEventListener('scroll', function() {
                const header = document.querySelector('header');
                if (window.scrollY > 50) {
                    header.style.boxShadow = '0 6px 12px rgba(0, 0, 0, 0.15)';
                } else {
                    header.style.boxShadow = '0 4px 6px rgba(0, 0, 0, 0.1)';
                }
            });
        });
        
        // وظائف التحكم بالفيديو
        function playVideo(videoId) {
            const video = document.getElementById(videoId);
            video.play();
        }
        
        function pauseVideo(videoId) {
            const video = document.getElementById(videoId);
            video.pause();
        }
        
        function restartVideo(videoId) {
            const video = document.getElementById(videoId);
            video.currentTime = 0;
            video.play();
        }
    </script>
</body>
</html>

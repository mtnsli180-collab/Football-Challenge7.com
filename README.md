<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <meta name="theme-color" content="#0a1931">
    <meta name="apple-mobile-web-app-capable" content="yes">
    <meta name="apple-mobile-web-app-status-bar-style" content="black-translucent">
    <title>تحدي الكرة الذهبية - اختبار معرفتك بكرة القدم</title>
    
    <!-- PWA Meta Tags -->
    <meta name="mobile-web-app-capable" content="yes">
    <meta name="application-name" content="تحدي الكرة الذهبية">
    <meta name="apple-mobile-web-app-title" content="الكرة الذهبية">
    <link rel="manifest" href="manifest.json">
    <link rel="icon" type="image/png" href="data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAYAAABzenr0AAAACXBIWXMAAAsTAAALEwEAmpwYAAABy0lEQVRYhe2Xz0sCQRTHP9lU7A8IGgpehCy86kUkIZ1D/4B/QP9AB8lTVJBXKTt0KKSLCGGHpIseInYQ7VKgiP5YIzuzss6OO+7WIfvBsrPz5vvevPdmdg3DMAhDmjDlB4ClSqVi5vN5GhoaEiq+vr5oZ2eH1tfX6fr6OlQhVk9Pj7G8vEwej4fMZrMQ+PDwQOvr63R0dERfX19hdw0rHA4bR0dH5PP5TAFra2u0urpK9/f3xszMDO3u7oaKxeKfd8Cy2+1GJpMx4vG4cE4mk4LpKga/3/83BwwGAvK9vT1aWlqis7MzKhaLwgG8h4KQz+czJicnaWJigrxer6EAeQ/8EjA3N0eJREKYX1hYoGQyKQqvF9nGx8fpcXGRRkdHdQSwWDjA7XbT2NgYzc/PGysrK7o2NcjlcjQ9PU3BYFAIhQvZ5k8Bk5OT1N/fT4lEghwOB2WzWU3o+OCJh4cHSiQS4oIfHBxUIxS9AIfDIdq0traKAa6uCAHc/t3d3eIql8uUy+WEgN7eXjUC0ApMl8vV8LJ6fn4W04IDWBcXF3R/f6+2B7iI4fHxUYy9Xi8NDQ1pwi8vLymfz4v1IAxAPh8fH+I0UaaLgDqgnhsbG2sK9fT0RCcnJ+L75eWlUYl4w7q5uVEjgK28ublBw9rY2CCHw6EG+v1++CJ/H7AsWQ5gfgAAAABJRU5ErkJggg==">
    
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Tajawal:wght@300;400;500;700;800&display=swap">
    
    <style>
        /* تضمين خط Tajawal محلياً لمنع الاعتماد على الإنترنت */
        @font-face {
            font-family: 'Tajawal';
            font-style: normal;
            font-weight: 300;
            src: local('Tajawal Light'), local('Tajawal-Light');
        }
        @font-face {
            font-family: 'Tajawal';
            font-style: normal;
            font-weight: 400;
            src: local('Tajawal Regular'), local('Tajawal-Regular');
        }
        @font-face {
            font-family: 'Tajawal';
            font-style: normal;
            font-weight: 700;
            src: local('Tajawal Bold'), local('Tajawal-Bold');
        }
        @font-face {
            font-family: 'Tajawal';
            font-style: normal;
            font-weight: 800;
            src: local('Tajawal ExtraBold'), local('Tajawal-ExtraBold');
        }
    </style>
    
    <style>
        /* CSS Reset للهواتف */
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            -webkit-tap-highlight-color: transparent;
        }

        :root {
            /* نظام الألوان */
            --primary: #0a1931;
            --secondary: #1a3a5f;
            --accent: #ffc107;
            --accent2: #ff5722;
            --success: #4caf50;
            --danger: #f44336;
            --info: #2196f3;
            --warning: #ff9800;
            --purple: #9c27b0;
            --dark: #0d1b2a;
            --light: #f8f9fa;
            
            /* خلفيات متدرجة */
            --bg-gradient: linear-gradient(135deg, var(--primary) 0%, var(--secondary) 100%);
            --card-gradient: linear-gradient(135deg, rgba(26, 58, 95, 0.9) 0%, rgba(10, 25, 49, 0.9) 100%);
            --accent-gradient: linear-gradient(135deg, var(--accent) 0%, var(--accent2) 100%);
            
            /* أحجام خطوط متجاوبة */
            --font-size-xs: clamp(0.75rem, 3vw, 0.875rem);
            --font-size-sm: clamp(0.875rem, 3.5vw, 1rem);
            --font-size-base: clamp(1rem, 4vw, 1.125rem);
            --font-size-lg: clamp(1.125rem, 4.5vw, 1.25rem);
            --font-size-xl: clamp(1.25rem, 5vw, 1.5rem);
            --font-size-2xl: clamp(1.5rem, 6vw, 2rem);
            --font-size-3xl: clamp(1.75rem, 7vw, 2.5rem);
            
            /* مسافات متجاوبة */
            --spacing-xs: clamp(0.25rem, 1.5vw, 0.5rem);
            --spacing-sm: clamp(0.5rem, 2vw, 1rem);
            --spacing-md: clamp(0.75rem, 3vw, 1.25rem);
            --spacing-lg: clamp(1rem, 4vw, 1.5rem);
            --spacing-xl: clamp(1.25rem, 5vw, 2rem);
            
            /* أنيميشنات */
            --transition-fast: 150ms ease;
            --transition-normal: 250ms ease;
            
            /* أنماط الحدود */
            --border-radius-sm: 12px;
            --border-radius-md: 20px;
            --border-radius-lg: 30px;
            
            /* مؤشرات اللمس */
            --touch-target-min: 44px;
        }

        body {
            font-family: 'Tajawal', sans-serif;
            background: var(--bg-gradient);
            color: var(--light);
            min-height: 100vh;
            min-height: -webkit-fill-available;
            overflow-x: hidden;
            padding: env(safe-area-inset-top) env(safe-area-inset-right) env(safe-area-inset-bottom) env(safe-area-inset-left);
            -webkit-font-smoothing: antialiased;
            -moz-osx-font-smoothing: grayscale;
        }

        /* تأثيرات الخلفية */
        .bg-pattern {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background-image: 
                radial-gradient(circle at 20% 80%, rgba(255, 152, 0, 0.1) 0%, transparent 20%),
                radial-gradient(circle at 80% 20%, rgba(33, 150, 243, 0.1) 0%, transparent 20%);
            z-index: -1;
        }

        /* زر تثبيت التطبيق */
        .install-btn {
            position: fixed;
            top: 12px;
            right: 12px;
            background: linear-gradient(135deg, #4caf50, #2e7d32);
            color: white;
            border: none;
            border-radius: 50px;
            padding: 10px 20px;
            font-family: 'Tajawal', sans-serif;
            font-weight: 600;
            font-size: 14px;
            cursor: pointer;
            display: none;
            align-items: center;
            gap: 8px;
            z-index: 1001;
            box-shadow: 0 4px 15px rgba(0, 0, 0, 0.3);
            transition: all 0.3s ease;
        }

        .install-btn:hover {
            transform: translateY(-2px);
            box-shadow: 0 6px 20px rgba(0, 0, 0, 0.4);
        }

        .install-btn i {
            font-size: 16px;
        }

        /* شاشة التحميل الحديثة الجديدة */
        .loading-modern {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: linear-gradient(135deg, #0a1931 0%, #1a3a5f 100%);
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            z-index: 3000;
            transition: opacity 0.5s ease, transform 0.5s ease;
        }

        .loading-modern.hidden {
            opacity: 0;
            transform: translateY(-100%);
        }

        .loading-container {
            text-align: center;
            position: relative;
            width: 100%;
            max-width: 400px;
            padding: 20px;
        }

        .loading-logo {
            width: 150px;
            height: 150px;
            background: var(--accent-gradient);
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            margin: 0 auto 30px;
            position: relative;
            box-shadow: 0 15px 35px rgba(255, 193, 7, 0.4);
            border: 5px solid rgba(255, 255, 255, 0.1);
        }

        .loading-logo i {
            font-size: 4.5rem;
            color: #000;
        }

        .loading-title {
            font-size: var(--font-size-3xl);
            font-weight: 800;
            background: linear-gradient(135deg, #ffc107, #ff5722, #2196f3);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
            margin-bottom: var(--spacing-md);
            position: relative;
            letter-spacing: 1px;
        }

        .loading-title::after {
            content: '';
            position: absolute;
            bottom: -10px;
            right: 50%;
            transform: translateX(50%);
            width: 100px;
            height: 4px;
            background: var(--accent-gradient);
            border-radius: 2px;
        }

        .loading-subtitle {
            font-size: var(--font-size-lg);
            color: rgba(255, 255, 255, 0.8);
            margin-bottom: var(--spacing-xl);
            font-weight: 300;
        }

        .loading-progress-container {
            width: 100%;
            max-width: 300px;
            margin: 0 auto;
        }

        .loading-progress {
            width: 100%;
            height: 8px;
            background: rgba(255, 255, 255, 0.1);
            border-radius: 4px;
            overflow: hidden;
            position: relative;
            margin-bottom: 15px;
        }

        .loading-progress-bar {
            position: absolute;
            top: 0;
            right: 0;
            height: 100%;
            width: 0%;
            background: linear-gradient(90deg, #ff5722, #ffc107, #2196f3);
            border-radius: 4px;
            transition: width 0.3s ease;
        }

        .loading-progress-text {
            display: flex;
            justify-content: space-between;
            font-size: var(--font-size-sm);
            color: rgba(255, 255, 255, 0.7);
        }

        .loading-developer {
            position: absolute;
            bottom: 30px;
            width: 100%;
            text-align: center;
            color: rgba(255, 255, 255, 0.6);
            font-size: var(--font-size-sm);
            padding: 0 20px;
        }

        .loading-developer span {
            color: var(--accent);
            font-weight: 600;
        }

        /* شعار الترحيب الحديث - يظهر من الأعلى جهة اليمين */
        .welcome-banner {
            position: fixed;
            top: 0;
            right: 0;
            width: 100%;
            background: linear-gradient(135deg, rgba(255, 193, 7, 0.95) 0%, rgba(255, 87, 34, 0.95) 100%);
            color: #000;
            padding: 15px;
            text-align: center;
            z-index: 2500;
            transform: translateY(-100%);
            transition: transform 0.6s cubic-bezier(0.175, 0.885, 0.32, 1.1);
            box-shadow: 0 4px 20px rgba(0, 0, 0, 0.3);
            border-bottom: 3px solid #000;
        }

        .welcome-banner.show {
            transform: translateY(0);
        }

        .welcome-banner.hide {
            transform: translateY(-100%);
        }

        .banner-content {
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 15px;
            flex-wrap: wrap;
        }

        .banner-icon {
            font-size: 1.8rem;
            animation: spin 3s linear infinite;
        }

        .banner-text {
            font-size: var(--font-size-lg);
            font-weight: 800;
            text-shadow: 0 2px 4px rgba(0, 0, 0, 0.2);
        }

        .developer-name {
            background: #000;
            color: var(--accent);
            padding: 5px 15px;
            border-radius: 30px;
            font-weight: bold;
            display: inline-flex;
            align-items: center;
            gap: 8px;
            margin-right: 10px;
        }

        .close-banner {
            position: absolute;
            left: 15px;
            top: 50%;
            transform: translateY(-50%);
            background: rgba(0, 0, 0, 0.3);
            border: none;
            color: #000;
            width: 30px;
            height: 30px;
            border-radius: 50%;
            cursor: pointer;
            font-weight: bold;
            display: flex;
            align-items: center;
            justify-content: center;
            transition: all 0.3s ease;
        }

        .close-banner:hover {
            background: rgba(0, 0, 0, 0.5);
            color: white;
        }

        @keyframes spin {
            0% { transform: rotate(0deg); }
            100% { transform: rotate(360deg); }
        }

        /* شريط التنقل السفلي */
        .bottom-nav {
            position: fixed;
            bottom: 0;
            left: 0;
            right: 0;
            background: rgba(13, 27, 42, 0.95);
            backdrop-filter: blur(20px);
            -webkit-backdrop-filter: blur(20px);
            border-top: 1px solid rgba(255, 255, 255, 0.1);
            display: flex;
            justify-content: space-around;
            padding: var(--spacing-sm) var(--spacing-md);
            z-index: 1000;
            height: 70px;
        }

        .nav-item {
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            gap: 4px;
            color: rgba(255, 255, 255, 0.6);
            text-decoration: none;
            font-size: var(--font-size-xs);
            flex: 1;
            transition: var(--transition-fast);
            min-height: var(--touch-target-min);
        }

        .nav-item.active {
            color: var(--accent);
        }

        .nav-item i {
            font-size: 1.5rem;
        }

        /* الحاوية الرئيسية */
        .container {
            max-width: 100%;
            padding: var(--spacing-md);
            padding-bottom: 80px;
            margin: 0 auto;
        }

        /* بطاقات */
        .card {
            background: var(--card-gradient);
            backdrop-filter: blur(10px);
            -webkit-backdrop-filter: blur(10px);
            border-radius: var(--border-radius-md);
            padding: var(--spacing-lg);
            margin-bottom: var(--spacing-md);
            border: 1px solid rgba(255, 255, 255, 0.1);
            transition: var(--transition-normal);
        }

        /* أزرار */
        .btn {
            display: flex;
            align-items: center;
            justify-content: center;
            gap: var(--spacing-sm);
            padding: var(--spacing-lg) var(--spacing-xl);
            border: none;
            border-radius: var(--border-radius-lg);
            font-family: inherit;
            font-size: var(--font-size-base);
            font-weight: 600;
            cursor: pointer;
            transition: var(--transition-normal);
            min-height: var(--touch-target-min);
            width: 100%;
            text-align: center;
        }

        .btn:active {
            transform: scale(0.98);
        }

        .btn-primary {
            background: var(--accent-gradient);
            color: #000;
            font-weight: 700;
        }

        .btn-secondary {
            background: rgba(255, 255, 255, 0.1);
            color: var(--light);
            border: 2px solid rgba(255, 255, 255, 0.2);
        }

        /* الشبكات */
        .grid {
            display: grid;
            gap: var(--spacing-md);
        }

        .grid-2 {
            grid-template-columns: repeat(2, 1fr);
        }

        .grid-3 {
            grid-template-columns: repeat(3, 1fr);
        }

        .grid-4 {
            grid-template-columns: repeat(4, 1fr);
        }

        @media (max-width: 768px) {
            .grid-4 {
                grid-template-columns: repeat(3, 1fr);
            }
        }

        @media (max-width: 480px) {
            .grid-2, .grid-3, .grid-4 {
                grid-template-columns: repeat(2, 1fr);
            }
        }

        /* رأس التطبيق */
        .app-header {
            text-align: center;
            padding: var(--spacing-lg) var(--spacing-md);
            margin-bottom: var(--spacing-lg);
            position: relative;
        }

        .app-header::after {
            content: '';
            position: absolute;
            bottom: 0;
            left: 10%;
            right: 10%;
            height: 3px;
            background: var(--accent-gradient);
            border-radius: 3px;
        }

        .app-title {
            font-size: var(--font-size-3xl);
            font-weight: 800;
            background: linear-gradient(135deg, #ffc107, #ff5722, #2196f3);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
            margin-bottom: var(--spacing-sm);
        }

        /* شاشات اللعبة */
        .game-screen {
            display: none;
        }

        .game-screen.active {
            display: block;
            animation: slideUp 0.3s ease;
        }

        @keyframes slideUp {
            from { opacity: 0; transform: translateY(20px); }
            to { opacity: 1; transform: translateY(0); }
        }

        /* تصميم مراحل التحدي المتطور */
        .stages-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(130px, 1fr));
            gap: var(--spacing-md);
            margin-bottom: var(--spacing-lg);
        }

        .stage-card {
            background: linear-gradient(135deg, rgba(255, 255, 255, 0.1) 0%, rgba(255, 255, 255, 0.05) 100%);
            border-radius: var(--border-radius-md);
            padding: var(--spacing-md);
            text-align: center;
            cursor: pointer;
            transition: all 0.3s cubic-bezier(0.175, 0.885, 0.32, 1.275);
            border: 2px solid rgba(255, 255, 255, 0.1);
            position: relative;
            min-height: 130px;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            overflow: hidden;
        }

        .stage-card::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            right: 0;
            height: 4px;
            background: var(--accent-gradient);
            transform: scaleX(0);
            transition: transform 0.3s ease;
        }

        .stage-card:hover::before, .stage-card:active::before {
            transform: scaleX(1);
        }

        .stage-card:hover, .stage-card:active {
            transform: translateY(-8px) scale(1.03);
            box-shadow: 0 15px 30px rgba(0, 0, 0, 0.3);
            border-color: var(--accent);
        }

        .stage-card.locked {
            opacity: 0.5;
            cursor: not-allowed;
            filter: grayscale(0.7);
        }

        .stage-card.locked:hover {
            transform: none;
            box-shadow: none;
            border-color: rgba(255, 255, 255, 0.1);
        }

        .stage-card.locked::before {
            background: rgba(255, 255, 255, 0.1);
        }

        .stage-card.completed {
            border-color: var(--success);
            background: linear-gradient(135deg, rgba(76, 175, 80, 0.15) 0%, rgba(76, 175, 80, 0.05) 100%);
        }

        .stage-card.completed::before {
            background: linear-gradient(135deg, var(--success) 0%, #2e7d32 100%);
            transform: scaleX(1);
        }

        .stage-card.current {
            border-color: var(--accent);
            background: linear-gradient(135deg, rgba(255, 193, 7, 0.15) 0%, rgba(255, 193, 7, 0.05) 100%);
            animation: pulse 2s infinite;
        }

        .stage-card.current::before {
            background: var(--accent-gradient);
            transform: scaleX(1);
        }

        .stage-number {
            font-size: 3rem;
            font-weight: 800;
            color: var(--accent);
            line-height: 1;
            margin-bottom: 8px;
            position: relative;
            z-index: 1;
            text-shadow: 0 2px 10px rgba(255, 193, 7, 0.3);
        }

        .stage-card.locked .stage-number {
            color: rgba(255, 255, 255, 0.5);
            text-shadow: none;
        }

        .stage-card.completed .stage-number {
            color: var(--success);
            text-shadow: 0 2px 10px rgba(76, 175, 80, 0.3);
        }

        .stage-info {
            font-size: var(--font-size-sm);
            color: rgba(255, 255, 255, 0.8);
            font-weight: 500;
            position: relative;
            z-index: 1;
        }

        .stage-card.completed .stage-info {
            color: var(--success);
        }

        .stage-progress {
            position: absolute;
            top: 8px;
            left: 8px;
            background: var(--accent-gradient);
            color: #000;
            font-size: 0.7rem;
            font-weight: bold;
            padding: 4px 8px;
            border-radius: 12px;
            box-shadow: 0 2px 8px rgba(0, 0, 0, 0.2);
        }

        .stage-card.completed .stage-progress {
            background: linear-gradient(135deg, var(--success) 0%, #2e7d32 100%);
            color: white;
        }

        .stage-difficulty {
            position: absolute;
            top: 8px;
            right: 8px;
            font-size: 0.7rem;
            padding: 2px 6px;
            border-radius: 8px;
            background: rgba(255, 255, 255, 0.1);
        }

        @keyframes pulse {
            0%, 100% { box-shadow: 0 0 0 0 rgba(255, 193, 7, 0.4); }
            50% { box-shadow: 0 0 0 10px rgba(255, 193, 7, 0); }
        }

        /* تقدم السؤال */
        .question-progress {
            display: flex;
            align-items: center;
            gap: var(--spacing-sm);
            margin-bottom: var(--spacing-lg);
        }

        .progress-bar {
            flex: 1;
            height: 8px;
            background: rgba(255, 255, 255, 0.1);
            border-radius: 4px;
            overflow: hidden;
        }

        .progress-fill {
            height: 100%;
            background: var(--accent-gradient);
            width: 0%;
            transition: width 0.5s ease;
        }

        /* السؤال - حجم متوسط */
        .question-container {
            text-align: center;
            margin-bottom: var(--spacing-xl);
        }

        .question-category {
            display: inline-block;
            padding: var(--spacing-xs) var(--spacing-md);
            background: rgba(33, 150, 243, 0.2);
            border-radius: var(--border-radius-lg);
            font-size: var(--font-size-sm);
            color: var(--info);
            margin-bottom: var(--spacing-md);
            border: 1px solid rgba(33, 150, 243, 0.3);
        }

        .question-text {
            font-size: var(--font-size-lg);
            line-height: 1.4;
            font-weight: 500;
            padding: var(--spacing-lg);
            background: rgba(0, 0, 0, 0.2);
            border-radius: var(--border-radius-md);
            border-right: 4px solid var(--accent);
        }

        /* خيارات الإجابة - حجم متوسط */
        .options-container {
            display: grid;
            grid-template-columns: 1fr 1fr;
            grid-template-rows: 1fr 1fr;
            gap: 10px;
            margin-bottom: var(--spacing-lg);
        }

        .option-item {
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            padding: 12px 8px;
            background: rgba(255, 255, 255, 0.05);
            border: 2px solid rgba(255, 255, 255, 0.1);
            border-radius: 12px;
            color: var(--light);
            text-align: center;
            cursor: pointer;
            transition: all 0.2s ease;
            min-height: 85px;
            position: relative;
        }

        .option-item:active {
            transform: scale(0.98);
        }

        .option-item.selected {
            background: rgba(33, 150, 243, 0.2);
            border-color: var(--info);
        }

        .option-item.correct {
            background: rgba(76, 175, 80, 0.3);
            border-color: var(--success);
            animation: pulse 0.5s ease;
        }

        .option-item.wrong {
            background: rgba(244, 67, 54, 0.3);
            border-color: var(--danger);
            animation: shake 0.5s ease;
        }

        @keyframes shake {
            0%, 100% { transform: translateX(0); }
            25% { transform: translateX(-5px); }
            75% { transform: translateX(5px); }
        }

        .option-letter {
            position: absolute;
            top: 8px;
            right: 8px;
            width: 28px;
            height: 28px;
            background: var(--accent-gradient);
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            font-weight: 700;
            font-size: var(--font-size-sm);
            color: #000;
        }

        .option-content {
            font-size: var(--font-size-base);
            text-align: center;
            line-height: 1.3;
            padding-top: 12px;
        }

        /* أدوات المساعدة */
        .lifelines-grid {
            display: grid;
            grid-template-columns: repeat(4, 1fr);
            gap: var(--spacing-sm);
            margin-bottom: var(--spacing-lg);
        }

        .lifeline-btn {
            padding: var(--spacing-md);
            background: rgba(0, 0, 0, 0.3);
            border: 2px solid rgba(255, 193, 7, 0.3);
            border-radius: var(--border-radius-md);
            color: var(--accent);
            cursor: pointer;
            transition: var(--transition-normal);
            display: flex;
            flex-direction: column;
            align-items: center;
            gap: var(--spacing-xs);
            min-height: 80px;
        }

        .lifeline-btn:disabled {
            opacity: 0.3;
            cursor: not-allowed;
        }

        .lifeline-btn:not(:disabled):active {
            transform: scale(0.95);
            background: rgba(255, 193, 7, 0.1);
        }

        .lifeline-btn i {
            font-size: 1.5rem;
        }

        .lifeline-btn span {
            font-size: var(--font-size-xs);
        }

        /* المؤقت */
        .timer-container {
            text-align: center;
            padding: var(--spacing-md);
            background: rgba(0, 0, 0, 0.3);
            border-radius: var(--border-radius-md);
            margin-bottom: var(--spacing-lg);
            border: 2px solid var(--accent);
            position: relative;
            overflow: hidden;
        }

        .timer-container::before {
            content: '';
            position: absolute;
            top: 0;
            right: 0;
            height: 100%;
            width: var(--timer-width, 100%);
            background: var(--accent);
            opacity: 0.2;
            transition: width 1s linear;
        }

        .timer {
            font-size: var(--font-size-xl);
            font-weight: 700;
            color: var(--accent);
            position: relative;
            z-index: 1;
        }

        .timer.danger {
            color: var(--danger);
            animation: blink 1s infinite;
        }

        @keyframes blink {
            0%, 100% { opacity: 1; }
            50% { opacity: 0.5; }
        }

        /* شاشة الترتيب */
        .ranking-list {
            max-height: 60vh;
            overflow-y: auto;
            -webkit-overflow-scrolling: touch;
        }

        .ranking-item {
            display: flex;
            align-items: center;
            gap: var(--spacing-md);
            padding: var(--spacing-md);
            margin-bottom: var(--spacing-sm);
            background: rgba(255, 255, 255, 0.05);
            border-radius: var(--border-radius-md);
            border-left: 4px solid var(--accent);
        }

        .ranking-item.current {
            background: rgba(255, 193, 7, 0.1);
            border-left-color: var(--accent2);
        }

        .rank-number {
            width: 40px;
            height: 40px;
            background: var(--accent-gradient);
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            font-weight: 700;
            font-size: var(--font-size-base);
            color: #000;
        }

        .rank-number.top-3 {
            background: linear-gradient(135deg, var(--purple), #7b1fa2);
            color: var(--light);
        }

        .player-info {
            flex: 1;
        }

        .player-name {
            font-weight: 600;
            font-size: var(--font-size-base);
        }

        .player-stats {
            display: flex;
            gap: var(--spacing-md);
            margin-top: 4px;
        }

        .stat {
            font-size: var(--font-size-xs);
            color: rgba(255, 255, 255, 0.7);
        }

        /* شاشة الإنجازات */
        .achievements-grid {
            display: grid;
            grid-template-columns: repeat(2, 1fr);
            gap: var(--spacing-md);
        }

        @media (max-width: 360px) {
            .achievements-grid {
                grid-template-columns: 1fr;
            }
        }

        .achievement-card {
            background: rgba(255, 255, 255, 0.05);
            border-radius: var(--border-radius-md);
            padding: var(--spacing-md);
            text-align: center;
            border: 2px solid rgba(255, 255, 255, 0.1);
        }

        .achievement-card.locked {
            opacity: 0.5;
        }

        .achievement-icon {
            width: 60px;
            height: 60px;
            background: var(--accent-gradient);
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            margin: 0 auto var(--spacing-sm);
            font-size: 1.5rem;
            color: #000;
        }

        .achievement-card.locked .achievement-icon {
            background: rgba(255, 255, 255, 0.1);
            color: rgba(255, 255, 255, 0.5);
        }

        /* شاشة المصمم */
        .designer-card {
            text-align: center;
            padding: var(--spacing-xl);
            background: rgba(255, 255, 255, 0.05);
            border-radius: var(--border-radius-lg);
            border: 2px solid var(--accent);
            margin: var(--spacing-lg) 0;
        }

        .designer-avatar {
            width: 120px;
            height: 120px;
            background: var(--accent-gradient);
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            margin: 0 auto var(--spacing-lg);
            font-size: 3rem;
            color: #000;
        }

        /* قسم تثبيت التطبيق في صفحة المطور */
        .install-section {
            background: linear-gradient(135deg, rgba(76, 175, 80, 0.1), rgba(46, 125, 50, 0.1));
            padding: var(--spacing-xl);
            border-radius: var(--border-radius-lg);
            border: 2px solid rgba(76, 175, 80, 0.3);
            margin: var(--spacing-xl) 0;
            text-align: center;
        }

        .install-title {
            font-size: var(--font-size-xl);
            color: var(--success);
            margin-bottom: var(--spacing-md);
            display: flex;
            align-items: center;
            justify-content: center;
            gap: var(--spacing-sm);
        }

        .install-description {
            font-size: var(--font-size-base);
            color: rgba(255, 255, 255, 0.9);
            margin-bottom: var(--spacing-lg);
            line-height: 1.6;
        }

        /* زر التثبيت الرئيسي */
        .install-main-btn {
            background: linear-gradient(135deg, #4caf50, #2e7d32);
            color: white;
            border: none;
            border-radius: var(--border-radius-lg);
            padding: var(--spacing-lg) var(--spacing-xl);
            font-family: 'Tajawal', sans-serif;
            font-weight: 700;
            font-size: var(--font-size-lg);
            cursor: pointer;
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 12px;
            width: 100%;
            margin: var(--spacing-lg) 0;
            transition: all 0.3s ease;
            box-shadow: 0 4px 15px rgba(0, 0, 0, 0.3);
        }

        .install-main-btn:hover {
            transform: translateY(-3px);
            box-shadow: 0 6px 20px rgba(0, 0, 0, 0.4);
        }

        .install-main-btn.installed {
            background: linear-gradient(135deg, #9c27b0, #7b1fa2);
            cursor: default;
        }

        .install-main-btn.installing {
            background: linear-gradient(135deg, #ff9800, #f57c00);
        }

        .install-features {
            display: grid;
            grid-template-columns: repeat(2, 1fr);
            gap: var(--spacing-md);
            margin: var(--spacing-xl) 0;
        }

        .install-feature {
            display: flex;
            align-items: center;
            gap: var(--spacing-sm);
            padding: var(--spacing-md);
            background: rgba(255, 255, 255, 0.05);
            border-radius: var(--border-radius-md);
            font-size: var(--font-size-sm);
        }

        .install-feature i {
            color: var(--success);
            font-size: 1.2rem;
        }

        /* أيقونة الإنستقرام الصغيرة في صفحة المطور */
        .instagram-small {
            display: inline-flex;
            align-items: center;
            justify-content: center;
            width: 40px;
            height: 40px;
            background: linear-gradient(135deg, #833ab4, #fd1d1d, #fcb045);
            border-radius: 50%;
            color: white;
            font-size: 1.2rem;
            text-decoration: none;
            transition: transform 0.3s ease;
            margin: 0 5px;
        }

        .instagram-small:hover {
            transform: scale(1.1);
        }

        /* زر الصوت الأصغر جداً */
        .sound-btn-tiny {
            position: fixed;
            top: 12px;
            left: 12px;
            width: 32px;
            height: 32px;
            background: rgba(255, 152, 0, 0.9);
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            cursor: pointer;
            z-index: 100;
            box-shadow: 0 2px 6px rgba(0, 0, 0, 0.3);
            border: 1px solid rgba(255, 255, 255, 0.2);
            transition: all 0.2s ease;
        }

        .sound-btn-tiny:hover {
            transform: scale(1.05);
            background: rgba(255, 152, 0, 1);
        }

        .sound-btn-tiny i {
            font-size: 0.9rem;
            color: white;
        }

        .sound-btn-tiny.sound-off {
            background: rgba(244, 67, 54, 0.9);
        }

        .sound-btn-tiny.sound-off:hover {
            background: rgba(244, 67, 54, 1);
        }

        /* النوافذ المنبثقة */
        .modal {
            position: fixed;
            top: 0;
            left: 0;
            right: 0;
            bottom: 0;
            background: rgba(0, 0, 0, 0.9);
            backdrop-filter: blur(10px);
            -webkit-backdrop-filter: blur(10px);
            display: flex;
            align-items: center;
            justify-content: center;
            padding: var(--spacing-md);
            z-index: 2000;
            opacity: 0;
            visibility: hidden;
            transition: var(--transition-normal);
        }

        .modal.active {
            opacity: 1;
            visibility: visible;
        }

        .modal-content {
            background: var(--card-gradient);
            border-radius: var(--border-radius-lg);
            padding: var(--spacing-xl);
            max-width: 500px;
            width: 100%;
            max-height: 90vh;
            overflow-y: auto;
            border: 2px solid var(--accent);
            transform: scale(0.9);
            transition: transform var(--transition-normal);
        }

        .modal.active .modal-content {
            transform: scale(1);
        }

        /* منع التحديد */
        .no-select {
            -webkit-user-select: none;
            -moz-user-select: none;
            -ms-user-select: none;
            user-select: none;
        }

        /* تأثيرات الكونفيتي */
        .confetti {
            position: fixed;
            width: 15px;
            height: 15px;
            background: var(--accent);
            top: -20px;
            z-index: 999;
            pointer-events: none;
        }

        /* تحسينات للوضع الأفقي */
        @media (orientation: landscape) and (max-height: 600px) {
            .bottom-nav {
                height: 60px;
            }
            
            .container {
                padding-bottom: 70px;
            }
            
            .question-text {
                font-size: var(--font-size-base);
                padding: var(--spacing-md);
            }
            
            .option-item {
                padding: 8px 6px;
                min-height: 70px;
            }
            
            .loading-logo {
                width: 100px;
                height: 100px;
                margin-bottom: 20px;
            }
            
            .loading-logo i {
                font-size: 3rem;
            }
            
            .loading-title {
                font-size: var(--font-size-2xl);
            }
            
            .welcome-banner {
                padding: 10px;
            }
            
            .banner-text {
                font-size: var(--font-size-base);
            }
            
            .stages-grid {
                grid-template-columns: repeat(6, 1fr);
                gap: var(--spacing-sm);
            }
            
            .stage-card {
                min-height: 90px;
                padding: var(--spacing-sm);
            }
            
            .stage-number {
                font-size: 2rem;
            }
        }

        /* دعم الشاشات الكبيرة */
        @media (min-width: 768px) {
            .container {
                max-width: 768px;
                margin: 0 auto;
            }
            
            .option-item {
                min-height: 95px;
            }
            
            .stages-grid {
                grid-template-columns: repeat(5, 1fr);
            }
        }

        /* تخصيص شريط التمرير */
        ::-webkit-scrollbar {
            width: 8px;
        }

        ::-webkit-scrollbar-track {
            background: rgba(0, 0, 0, 0.2);
            border-radius: 4px;
        }

        ::-webkit-scrollbar-thumb {
            background: var(--accent);
            border-radius: 4px;
        }

        /* حالة عدم الاتصال */
        .offline-message {
            position: fixed;
            top: 0;
            left: 0;
            right: 0;
            background: linear-gradient(135deg, #f44336, #d32f2f);
            color: white;
            padding: 10px;
            text-align: center;
            z-index: 3001;
            transform: translateY(-100%);
            transition: transform 0.3s ease;
        }

        .offline-message.show {
            transform: translateY(0);
        }

        /* زر التحديث للتطبيق */
        .update-btn {
            position: fixed;
            bottom: 80px;
            right: 20px;
            background: linear-gradient(135deg, #2196f3, #0d47a1);
            color: white;
            border: none;
            border-radius: 50px;
            padding: 10px 20px;
            font-family: 'Tajawal', sans-serif;
            font-weight: 600;
            font-size: 14px;
            cursor: pointer;
            display: none;
            align-items: center;
            gap: 8px;
            z-index: 1001;
            box-shadow: 0 4px 15px rgba(0, 0, 0, 0.3);
            transition: all 0.3s ease;
        }

        .update-btn:hover {
            transform: translateY(-2px);
        }
        
        /* إرشادات التثبيت */
        .install-guide {
            position: fixed;
            bottom: 160px;
            right: 20px;
            background: linear-gradient(135deg, #9c27b0, #7b1fa2);
            color: white;
            padding: 15px;
            border-radius: 15px;
            max-width: 300px;
            font-family: 'Tajawal', sans-serif;
            z-index: 1000;
            box-shadow: 0 5px 20px rgba(0,0,0,0.3);
            animation: slideInRight 0.5s ease;
            display: none;
        }
        
        .install-guide.show {
            display: block;
        }
        
        .install-guide-content {
            display: flex;
            flex-direction: column;
            gap: 10px;
        }
        
        .install-guide-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
        }
        
        .install-guide-close {
            background: none;
            border: none;
            color: white;
            font-size: 1.5rem;
            cursor: pointer;
        }
        
        .install-steps {
            display: flex;
            flex-direction: column;
            gap: 8px;
            margin: 10px 0;
        }
        
        .install-step {
            display: flex;
            align-items: center;
            gap: 8px;
            font-size: 0.9rem;
        }
        
        .install-step-number {
            background: white;
            color: #9c27b0;
            width: 24px;
            height: 24px;
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            font-weight: bold;
            font-size: 0.8rem;
        }
        
        @keyframes slideInRight {
            from { transform: translateX(100%); opacity: 0; }
            to { transform: translateX(0); opacity: 1; }
        }
        
        @keyframes slideOutRight {
            from { transform: translateX(0); opacity: 1; }
            to { transform: translateX(100%); opacity: 0; }
        }
        
        /* تحسينات PWA */
        @media (display-mode: standalone) {
            body {
                padding-top: env(safe-area-inset-top);
                padding-bottom: env(safe-area-inset-bottom);
            }
            
            .bottom-nav {
                padding-bottom: env(safe-area-inset-bottom);
                height: 80px;
            }
            
            .install-btn, .update-btn {
                display: none !important;
            }
        }
        
        /* إشعار التثبيت */
        .install-notification {
            position: fixed;
            top: 20px;
            right: 20px;
            left: 20px;
            background: linear-gradient(135deg, #4caf50, #2e7d32);
            color: white;
            padding: 15px;
            border-radius: 10px;
            display: flex;
            align-items: center;
            justify-content: space-between;
            z-index: 1002;
            box-shadow: 0 4px 15px rgba(0,0,0,0.3);
            transform: translateY(-100px);
            opacity: 0;
            transition: all 0.3s ease;
        }
        
        .install-notification.show {
            transform: translateY(0);
            opacity: 1;
        }
        
        .install-notification-content {
            display: flex;
            align-items: center;
            gap: 10px;
            flex: 1;
        }
        
        .install-notification-close {
            background: none;
            border: none;
            color: white;
            font-size: 1.2rem;
            cursor: pointer;
        }
    </style>
</head>
<body class="no-select">
    <!-- رسالة عدم الاتصال -->
    <div class="offline-message" id="offlineMessage">
        <i class="fas fa-wifi-slash"></i> أنت الآن في وضع عدم الاتصال - اللعبة تعمل بدون إنترنت
    </div>

    <!-- زر تثبيت التطبيق -->
    <button class="install-btn" id="installBtn">
        <i class="fas fa-download"></i> تثبيت التطبيق
    </button>

    <!-- زر تحديث التطبيق -->
    <button class="update-btn" id="updateBtn">
        <i class="fas fa-sync-alt"></i> تحديث التطبيق
    </button>

    <!-- إشعار التثبيت -->
    <div class="install-notification" id="installNotification">
        <div class="install-notification-content">
            <i class="fas fa-download"></i>
            <div>
                <strong>تثبيت التطبيق</strong>
                <div style="font-size: 0.8rem;">احصل على تجربة أفضل مع التطبيق المثبت</div>
            </div>
        </div>
        <div>
            <button class="install-notification-close" id="closeNotification">×</button>
        </div>
    </div>

    <!-- إرشادات التثبيت -->
    <div class="install-guide" id="installGuide">
        <div class="install-guide-content">
            <div class="install-guide-header">
                <strong>كيفية تثبيت التطبيق</strong>
                <button class="install-guide-close" id="closeGuide">×</button>
            </div>
            <div class="install-steps">
                <div class="install-step">
                    <div class="install-step-number">1</div>
                    <span>اضغط على زر القائمة (النقاط الثلاث)</span>
                </div>
                <div class="install-step">
                    <div class="install-step-number">2</div>
                    <span>اختر "تثبيت التطبيق" أو "Add to Home Screen"</span>
                </div>
                <div class="install-step">
                    <div class="install-step-number">3</div>
                    <span>اتبع التعليمات لتثبيت التطبيق</span>
                </div>
            </div>
            <button class="btn btn-primary" id="installFromGuide" style="padding: 8px; font-size: 0.9rem;">
                <i class="fas fa-download"></i> تثبيت الآن
            </button>
        </div>
    </div>

    <!-- تأثيرات الخلفية -->
    <div class="bg-pattern"></div>

    <!-- شاشة التحميل الحديثة الجديدة -->
    <div class="loading-modern" id="loadingScreen">
        <div class="loading-container">
            <div class="loading-logo">
                <i class="fas fa-futbol"></i>
            </div>
            
            <h1 class="loading-title">تحدي الكرة الذهبية</h1>
            <p class="loading-subtitle">اختبار معرفتك بكرة القدم</p>
            
            <div class="loading-progress-container">
                <div class="loading-progress">
                    <div class="loading-progress-bar" id="loadingBar"></div>
                </div>
                <div class="loading-progress-text">
                    <span>جاري التحميل</span>
                    <span id="loadingPercent">0%</span>
                </div>
            </div>
            
            <div class="loading-developer">
                تم التطوير بواسطة <span>مثنى 🧑🏻‍💻</span>
            </div>
        </div>
    </div>

    <!-- شعار الترحيب الحديث - يظهر من الأعلى -->
    <div class="welcome-banner" id="welcomeBanner">
        <button class="close-banner" id="closeBanner">×</button>
        <div class="banner-content">
            <div class="banner-icon">
                <i class="fas fa-laptop-code"></i>
            </div>
            <div class="banner-text">
                تم تصميم وبرمجة هذه اللعبة بواسطة
                <span class="developer-name">
                    <i class="fas fa-code"></i>
                    مثنى 🧑🏻‍💻
                </span>
            </div>
        </div>
    </div>

    <!-- زر التحكم بالصوت الأصغر جداً -->
    <div class="sound-btn-tiny" id="soundBtn">
        <i class="fas fa-volume-up"></i>
    </div>

    <!-- الحاوية الرئيسية -->
    <div class="container">
        <!-- الشاشة الرئيسية -->
        <div class="game-screen active" id="homeScreen">
            <div class="app-header">
                <h1 class="app-title">
                    <i class="fas fa-futbol"></i> تحدّي الكرة الذهبية
                </h1>
                <p style="color: rgba(255, 255, 255, 0.7); font-size: var(--font-size-sm);">
                    اختبر معرفتك بكرة القدم! أي إجابة خاطئة تنهي اللعبة!
                </p>
            </div>

            <div class="card">
                <div style="text-align: center; margin-bottom: var(--spacing-lg);">
                    <h2 style="font-size: var(--font-size-xl); margin-bottom: var(--spacing-sm);">
                        مرحباً، <span id="playerName" style="color: var(--accent); cursor: pointer;">اللاعب</span>
                    </h2>
                    <div class="grid grid-3" style="gap: var(--spacing-sm);">
                        <div style="text-align: center; padding: var(--spacing-sm); background: rgba(0, 0, 0, 0.2); border-radius: var(--border-radius-sm);">
                            <div style="font-size: var(--font-size-lg); font-weight: bold; color: var(--accent);" id="playerLevel">1</div>
                            <div style="font-size: var(--font-size-xs);">المستوى</div>
                        </div>
                        <div style="text-align: center; padding: var(--spacing-sm); background: rgba(0, 0, 0, 0.2); border-radius: var(--border-radius-sm);">
                            <div style="font-size: var(--font-size-lg); font-weight: bold; color: var(--accent);" id="playerPoints">0</div>
                            <div style="font-size: var(--font-size-xs);">النقاط</div>
                        </div>
                        <div style="text-align: center; padding: var(--spacing-sm); background: rgba(0, 0, 0, 0.2); border-radius: var(--border-radius-sm);">
                            <div style="font-size: var(--font-size-lg); font-weight: bold; color: var(--accent);" id="playerRank">#0</div>
                            <div style="font-size: var(--font-size-xs);">الترتيب</div>
                        </div>
                    </div>
                </div>

                <div class="grid" style="gap: var(--spacing-md);">
                    <button class="btn btn-primary" id="startChallengeBtn">
                        <i class="fas fa-play-circle"></i>
                        بدء التحدي
                    </button>
                    <button class="btn btn-secondary" id="dailyChallengeBtn">
                        <i class="fas fa-calendar-star"></i>
                        التحدي اليومي
                    </button>
                </div>
                
                <div style="margin-top: var(--spacing-lg); padding: var(--spacing-md); background: rgba(255, 0, 0, 0.1); border-radius: var(--border-radius-sm); border: 1px solid var(--danger);">
                    <div style="display: flex; align-items: center; gap: var(--spacing-sm);">
                        <i class="fas fa-exclamation-triangle" style="color: var(--danger);"></i>
                        <span style="font-size: var(--font-size-sm); color: var(--light);">
                            <strong>قاعدة جديدة:</strong> أي إجابة خاطئة تنهي اللعبة!
                        </span>
                    </div>
                </div>
            </div>

            <div class="card">
                <h3 style="font-size: var(--font-size-lg); margin-bottom: var(--spacing-md); color: var(--accent);">
                    <i class="fas fa-trophy"></i> المتصدرون
                </h3>
                <div class="ranking-list" id="homeRankingList">
                    <!-- سيتم ملؤها ديناميكياً -->
                </div>
            </div>
        </div>

        <!-- شاشة المراحل -->
        <div class="game-screen" id="stagesScreen">
            <div class="app-header">
                <h1 class="app-title">
                    <i class="fas fa-layer-group"></i> مراحل التحدي
                </h1>
                <p style="color: rgba(255, 255, 255, 0.7); font-size: var(--font-size-sm);">
                    150 سؤال مقسمة على 15 مرحلة
                </p>
            </div>

            <div class="card">
                <div style="display: flex; justify-content: space-between; align-items: center; margin-bottom: var(--spacing-lg);">
                    <button class="btn btn-secondary" id="backToHomeBtn" style="width: auto; padding: var(--spacing-sm) var(--spacing-md);">
                        <i class="fas fa-arrow-right"></i> رجوع
                    </button>
                    <div style="text-align: center;">
                        <div style="font-size: var(--font-size-sm); color: rgba(255, 255, 255, 0.7);">التقدم العام</div>
                        <div class="progress-bar" style="width: 200px;">
                            <div class="progress-fill" id="overallProgressBar" style="width: 0%;"></div>
                        </div>
                        <div style="font-size: var(--font-size-sm); color: var(--accent); margin-top: 4px;">
                            <span id="completedStages">0</span>/15 مرحلة
                        </div>
                    </div>
                </div>

                <div class="stages-grid" id="stagesGrid">
                    <!-- سيتم ملؤها ديناميكياً -->
                </div>
            </div>

            <div class="card">
                <h3 style="font-size: var(--font-size-lg); margin-bottom: var(--spacing-md); color: var(--accent);">
                    <i class="fas fa-info-circle"></i> معلومات المراحل
                </h3>
                <ul style="list-style: none; padding-right: 0;">
                    <li style="padding: var(--spacing-sm) 0; border-bottom: 1px solid rgba(255,255,255,0.1);">
                        <i class="fas fa-lock-open" style="color: var(--success); margin-left: var(--spacing-sm);"></i>
                        المرحلة المفتوحة: يمكنك البدء بها
                    </li>
                    <li style="padding: var(--spacing-sm) 0; border-bottom: 1px solid rgba(255,255,255,0.1);">
                        <i class="fas fa-lock" style="color: var(--danger); margin-left: var(--spacing-sm);"></i>
                        المرحلة المقفلة: تحتاج إكمال المرحلة السابقة
                    </li>
                    <li style="padding: var(--spacing-sm) 0; border-bottom: 1px solid rgba(255,255,255,0.1);">
                        <i class="fas fa-check-circle" style="color: var(--success); margin-left: var(--spacing-sm);"></i>
                        المرحلة المكتملة: أنجزتها بنجاح
                    </li>
                    <li style="padding: var(--spacing-sm) 0;">
                        <i class="fas fa-star" style="color: var(--accent); margin-left: var(--spacing-sm);"></i>
                        كل مرحلة تحتوي على 10 أسئلة
                    </li>
                </ul>
            </div>
        </div>

        <!-- شاشة اللعبة -->
        <div class="game-screen" id="gameScreen">
            <div style="display: flex; justify-content: space-between; align-items: center; margin-bottom: var(--spacing-lg);">
                <button class="btn btn-secondary" id="pauseGameBtn" style="width: auto; padding: var(--spacing-sm) var(--spacing-md);">
                    <i class="fas fa-pause"></i>
                </button>
                <div class="question-progress">
                    <span style="font-size: var(--font-size-sm);">سؤال <span id="currentQuestionNum">1</span>/<span id="totalQuestions">10</span></span>
                    <div class="progress-bar">
                        <div class="progress-fill" id="questionProgressBar"></div>
                    </div>
                </div>
            </div>

            <div class="card">
                <div class="question-container">
                    <div class="question-category" id="questionCategory">عام</div>
                    <div class="question-text" id="questionText">
                        يتم تحميل السؤال...
                    </div>
                </div>

                <!-- تصميم الإجابات بحجم متوسط -->
                <div class="options-container" id="optionsGrid">
                    <!-- سيتم ملؤها ديناميكياً -->
                </div>

                <div class="timer-container">
                    <div class="timer" id="timerDisplay">30</div>
                </div>

                <div class="lifelines-grid">
                    <button class="lifeline-btn" id="lifeline50">
                        <i class="fas fa-adjust"></i>
                        <span>50:50</span>
                    </button>
                    <button class="lifeline-btn" id="lifelineHint">
                        <i class="fas fa-lightbulb"></i>
                        <span>تلميح</span>
                    </button>
                    <button class="lifeline-btn" id="lifelineSkip">
                        <i class="fas fa-forward"></i>
                        <span>تخطي</span>
                    </button>
                    <button class="lifeline-btn" id="lifelineAudience">
                        <i class="fas fa-users"></i>
                        <span>جمهور</span>
                    </button>
                </div>

                <button class="btn btn-primary" id="submitAnswerBtn" disabled>
                    <i class="fas fa-check-circle"></i>
                    تأكيد الإجابة
                </button>
            </div>
        </div>

        <!-- شاشة الترتيب -->
        <div class="game-screen" id="rankingScreen">
            <div class="app-header">
                <h1 class="app-title">
                    <i class="fas fa-trophy"></i> ترتيب الرصيد
                </h1>
            </div>

            <div class="card">
                <div style="display: flex; gap: var(--spacing-sm); margin-bottom: var(--spacing-lg); overflow-x: auto; padding-bottom: var(--spacing-sm);">
                    <button class="btn btn-secondary ranking-tab active" data-tab="global" style="white-space: nowrap;">
                        المتصدرون
                    </button>
                    <button class="btn btn-secondary ranking-tab" data-tab="weekly" style="white-space: nowrap;">
                        الأسبوعي
                    </button>
                    <button class="btn btn-secondary ranking-tab" data-tab="monthly" style="white-space: nowrap;">
                        الشهري
                    </button>
                </div>

                <div class="ranking-list" id="rankingListContent">
                    <!-- سيتم ملؤها ديناميكياً -->
                </div>
            </div>
        </div>

        <!-- شاشة الإنجازات -->
        <div class="game-screen" id="achievementsScreen">
            <div class="app-header">
                <h1 class="app-title">
                    <i class="fas fa-medal"></i> الإنجازات
                </h1>
            </div>

            <div class="card">
                <div style="text-align: center; margin-bottom: var(--spacing-lg);">
                    <div style="font-size: var(--font-size-sm); color: rgba(255, 255, 255, 0.7);">
                        إنجازات مكتملة
                    </div>
                    <div style="font-size: var(--font-size-2xl); font-weight: bold; color: var(--accent);">
                        <span id="achievementsCompleted">0</span>/<span id="achievementsTotal">12</span>
                    </div>
                </div>

                <div class="achievements-grid" id="achievementsGrid">
                    <!-- سيتم ملؤها ديناميكياً -->
                </div>
            </div>
        </div>

        <!-- شاشة المصمم -->
        <div class="game-screen" id="designerScreen">
            <div class="app-header">
                <h1 class="app-title">
                    <i class="fas fa-code"></i> عن المطور
                </h1>
            </div>

            <div class="designer-card">
                <div class="designer-avatar">
                    <i class="fas fa-laptop-code"></i>
                </div>
                <h2 style="font-size: var(--font-size-2xl); color: var(--accent); margin-bottom: var(--spacing-md);">
                    مثنى 🧑🏻‍💻
                </h2>
                <p style="font-size: var(--font-size-lg); margin-bottom: var(--spacing-lg);">
                    مطور واجهات مستخدم وتطبيقات ويب تفاعلية
                </p>
                
                <!-- قسم تثبيت التطبيق -->
                <div class="install-section">
                    <h3 class="install-title">
                        <i class="fas fa-download"></i> تثبيت اللعبة على هاتفك
                    </h3>
                    
                    <p class="install-description">
                        احصل على تجربة أفضل مع التطبيق المثبت! استمتع باللعبة بدون الحاجة للمتصفح، مع إشعارات وإمكانية اللعب بدون اتصال.
                    </p>
                    
                    <div class="install-features">
                        <div class="install-feature">
                            <i class="fas fa-bolt"></i>
                            <span>تشغيل سريع</span>
                        </div>
                        <div class="install-feature">
                            <i class="fas fa-wifi-slash"></i>
                            <span>عمل بدون إنترنت</span>
                        </div>
                        <div class="install-feature">
                            <i class="fas fa-mobile-alt"></i>
                            <span>تجربة كالتطبيق</span>
                        </div>
                        <div class="install-feature">
                            <i class="fas fa-bell"></i>
                            <span>إشعارات التحديات</span>
                        </div>
                    </div>
                    
                    <!-- زر التثبيت الرئيسي -->
                    <button class="install-main-btn" id="installMainBtn">
                        <i class="fas fa-download"></i>
                        <span id="installBtnText">تثبيت اللعبة على الهاتف</span>
                    </button>
                    
                    <!-- معلومات التثبيت -->
                    <div style="margin-top: var(--spacing-md); font-size: var(--font-size-xs); color: rgba(255, 255, 255, 0.7); text-align: center;">
                        <i class="fas fa-info-circle"></i>
                        سوف تظهر لك رسالة تأكيد التثبيت من المتصفح
                    </div>
                </div>
                
                <!-- قسم التواصل مع المطور -->
                <div style="background: linear-gradient(135deg, rgba(131, 58, 180, 0.1), rgba(253, 29, 29, 0.1), rgba(252, 176, 69, 0.1)); 
                         padding: var(--spacing-lg); 
                         border-radius: var(--border-radius-md); 
                         border: 2px solid rgba(131, 58, 180, 0.3);
                         margin-bottom: var(--spacing-xl);">
                    <h3 style="font-size: var(--font-size-lg); color: var(--accent); margin-bottom: var(--spacing-md);">
                        <i class="fas fa-comments"></i> تواصل معي على الإنستقرام
                    </h3>
                    <p style="font-size: var(--font-size-base); margin-bottom: var(--spacing-md); color: rgba(255, 255, 255, 0.9);">
                        لديك اقتراحات لتطوير اللعبة؟<br>
                        أو تريد لعبة مخصصة لمشروعك؟
                    </p>
                    
                    <!-- رابط الإنستقرام الصغير -->
                    <div style="display: flex; justify-content: center; align-items: center; gap: 10px; margin-bottom: var(--spacing-md);">
                        <a href="https://www.instagram.com/th.7wi?igsh=MTI3MmVxNTNyOTdsMA==" 
                           target="_blank" 
                           class="instagram-small"
                           title="مثنى على الإنستقرام">
                            <i class="fab fa-instagram"></i>
                        </a>
                        <span style="font-size: var(--font-size-base);">
                            @th.7wi
                        </span>
                    </div>
                    
                    <div style="font-size: var(--font-size-sm); color: rgba(255, 255, 255, 0.7); text-align: center;">
                        اضغط على الأيقونة للذهاب مباشرة إلى الحساب
                    </div>
                </div>

                <p style="font-size: var(--font-size-base); color: rgba(255, 255, 255, 0.8); margin-bottom: var(--spacing-xl);">
                    تحدّي الكرة الذهبية هو لعبة تفاعلية تختبر معرفتك بكرة القدم<br>
                    تم تطويرها باستخدام أحدث تقنيات الويب وتحتوي على 150+ سؤال حقيقي
                </p>
                <div class="grid grid-2" style="gap: var(--spacing-md);">
                    <button class="btn btn-secondary" id="backFromDesignerBtn">
                        <i class="fas fa-home"></i>
                        الرئيسية
                    </button>
                    <button class="btn btn-primary" id="shareGameBtn">
                        <i class="fas fa-share"></i>
                        مشاركة اللعبة
                    </button>
                </div>
            </div>

            <div class="card">
                <h3 style="font-size: var(--font-size-lg); margin-bottom: var(--spacing-md); color: var(--accent);">
                    <i class="fas fa-cogs"></i> مميزات اللعبة
                </h3>
                <ul style="list-style: none; padding-right: 0;">
                    <li style="padding: var(--spacing-sm) 0; border-bottom: 1px solid rgba(255,255,255,0.1);">
                        <i class="fas fa-check" style="color: var(--success); margin-left: var(--spacing-sm);"></i>
                        150+ سؤال حقيقي في كرة القدم
                    </li>
                    <li style="padding: var(--spacing-sm) 0; border-bottom: 1px solid rgba(255,255,255,0.1);">
                        <i class="fas fa-check" style="color: var(--success); margin-left: var(--spacing-sm);"></i>
                        نظام نقاط وتحديات يومية
                    </li>
                    <li style="padding: var(--spacing-sm) 0; border-bottom: 1px solid rgba(255,255,255,0.1);">
                        <i class="fas fa-check" style="color: var(--success); margin-left: var(--spacing-sm);"></i>
                        مساعدات ذكية (50:50، تلميح، تخطي)
                    </li>
                    <li style="padding: var(--spacing-sm) 0; border-bottom: 1px solid rgba(255,255,255,0.1);">
                        <i class="fas fa-check" style="color: var(--success); margin-left: var(--spacing-sm);"></i>
                        لوحة متصدرين وتحديات أسبوعية
                    </li>
                    <li style="padding: var(--spacing-sm) 0;">
                        <i class="fas fa-check" style="color: var(--success); margin-left: var(--spacing-sm);"></i>
                        نظام التحدي: أي إجابة خاطئة تنهي اللعبة!
                    </li>
                </ul>
            </div>
        </div>
    </div>

    <!-- التنقل السفلي -->
    <nav class="bottom-nav">
        <a href="#home" class="nav-item active" data-screen="homeScreen">
            <i class="fas fa-home"></i>
            <span>الرئيسية</span>
        </a>
        <a href="#game" class="nav-item" data-screen="gameScreen">
            <i class="fas fa-gamepad"></i>
            <span>اللعب</span>
        </a>
        <a href="#ranking" class="nav-item" data-screen="rankingScreen">
            <i class="fas fa-trophy"></i>
            <span>الترتيب</span>
        </a>
        <a href="#achievements" class="nav-item" data-screen="achievementsScreen">
            <i class="fas fa-medal"></i>
            <span>الإنجازات</span>
        </a>
        <a href="#designer" class="nav-item" data-screen="designerScreen">
            <i class="fas fa-code"></i>
            <span>المطور</span>
        </a>
    </nav>

    <!-- نافذة الإعدادات -->
    <div class="modal" id="settingsModal">
        <div class="modal-content">
            <h2 style="font-size: var(--font-size-xl); margin-bottom: var(--spacing-lg); color: var(--accent);">
                <i class="fas fa-cog"></i> الإعدادات
            </h2>

            <div style="margin-bottom: var(--spacing-xl);">
                <div style="margin-bottom: var(--spacing-lg);">
                    <label style="display: block; margin-bottom: var(--spacing-sm); font-weight: 500;">اسم اللاعب</label>
                    <input type="text" id="playerNameInput" style="width: 100%; padding: var(--spacing-md); background: rgba(255, 255, 255, 0.1); border: 2px solid rgba(255, 255, 255, 0.2); border-radius: var(--border-radius-md); color: var(--light); font-size: var(--font-size-base);" value="اللاعب">
                </div>

                <div style="margin-bottom: var(--spacing-lg);">
                    <label style="display: block; margin-bottom: var(--spacing-sm); font-weight: 500;">صعوبة اللعبة</label>
                    <select id="difficultySelect" style="width: 100%; padding: var(--spacing-md); background: rgba(255, 255, 255, 0.1); border: 2px solid rgba(255, 255, 255, 0.2); border-radius: var(--border-radius-md); color: var(--light); font-size: var(--font-size-base);">
                        <option value="easy">سهل</option>
                        <option value="medium" selected>متوسط</option>
                        <option value="hard">صعب</option>
                    </select>
                </div>

                <div style="margin-bottom: var(--spacing-lg);">
                    <label style="display: block; margin-bottom: var(--spacing-sm); font-weight: 500;">عدد الأسئلة</label>
                    <select id="questionsCountSelect" style="width: 100%; padding: var(--spacing-md); background: rgba(255, 255, 255, 0.1); border: 2px solid rgba(255, 255, 255, 0.2); border-radius: var(--border-radius-md); color: var(--light); font-size: var(--font-size-base);">
                        <option value="5">5 أسئلة</option>
                        <option value="10" selected>10 أسئلة</option>
                        <option value="15">15 أسئلة</option>
                    </select>
                </div>

                <div style="display: flex; justify-content: space-between; align-items: center; padding: var(--spacing-md); background: rgba(0, 0, 0, 0.2); border-radius: var(--border-radius-md);">
                    <span>الموسيقى والمؤثرات</span>
                    <div style="position: relative; display: inline-block; width: 60px; height: 30px;">
                        <input type="checkbox" id="soundToggle" checked style="opacity: 0; width: 0; height: 0;">
                        <label for="soundToggle" style="position: absolute; cursor: pointer; top: 0; left: 0; right: 0; bottom: 0; background-color: rgba(255, 255, 255, 0.2); border-radius: 30px; transition: .4s;">
                            <span style="position: absolute; content: ''; height: 22px; width: 22px; left: 4px; bottom: 4px; background-color: white; border-radius: 50%; transition: .4s;"></span>
                        </label>
                    </div>
                </div>
            </div>

            <div class="grid grid-2" style="gap: var(--spacing-md);">
                <button class="btn btn-secondary" id="closeSettingsBtn">
                    <i class="fas fa-times"></i>
                    إغلاق
                </button>
                <button class="btn btn-primary" id="saveSettingsBtn">
                    <i class="fas fa-save"></i>
                    حفظ
                </button>
            </div>
        </div>
    </div>

    <!-- نافذة النتيجة -->
    <div class="modal" id="resultModal">
        <div class="modal-content">
            <h2 style="font-size: var(--font-size-xl); margin-bottom: var(--spacing-lg); color: var(--accent);" id="resultTitle">
                <i class="fas fa-trophy"></i> تهانينا!
            </h2>

            <div style="text-align: center; margin-bottom: var(--spacing-xl);">
                <div style="font-size: var(--font-size-lg); margin-bottom: var(--spacing-md);" id="resultMessage">
                    لقد أنهيت التحدي بنجاح!
                </div>
                
                <div style="font-size: var(--font-size-2xl); font-weight: bold; color: var(--accent); margin-bottom: var(--spacing-lg);">
                    <span id="resultPoints">0</span> نقطة
                </div>

                <div style="background: rgba(0, 0, 0, 0.2); padding: var(--spacing-md); border-radius: var(--border-radius-md); margin-bottom: var(--spacing-md);">
                    <div style="font-size: var(--font-size-sm); color: rgba(255, 255, 255, 0.7); margin-bottom: var(--spacing-xs);">
                        الإجابات الصحيحة
                    </div>
                    <div style="font-size: var(--font-size-xl); font-weight: bold; color: var(--success);">
                        <span id="correctAnswersCount">0</span>/<span id="totalQuestionsCount">10</span>
                    </div>
                </div>

                <div style="background: rgba(0, 0, 0, 0.2); padding: var(--spacing-md); border-radius: var(--border-radius-md); margin-bottom: var(--spacing-md);">
                    <div style="font-size: var(--font-size-sm); color: rgba(255, 255, 255, 0.7); margin-bottom: var(--spacing-xs);">
                        التقدم في المستوى
                    </div>
                    <div class="progress-bar">
                        <div class="progress-fill" id="levelProgressBar" style="width: 0%;"></div>
                    </div>
                    <div style="font-size: var(--font-size-sm); color: var(--accent); margin-top: var(--spacing-xs);">
                        المستوى <span id="currentLevelResult">1</span>
                    </div>
                </div>

                <div id="newAchievement" style="display: none; background: rgba(255, 193, 7, 0.1); padding: var(--spacing-md); border-radius: var(--border-radius-md); border: 2px solid var(--accent); margin-top: var(--spacing-md);">
                    <i class="fas fa-star" style="color: var(--accent); margin-right: var(--spacing-sm);"></i>
                    <span id="achievementText">إنجاز جديد!</span>
                </div>
                
                <div id="lostGame" style="display: none; background: rgba(244, 67, 54, 0.1); padding: var(--spacing-md); border-radius: var(--border-radius-md); border: 2px solid var(--danger); margin-top: var(--spacing-md);">
                    <i class="fas fa-times-circle" style="color: var(--danger); margin-right: var(--spacing-sm);"></i>
                    <span style="color: var(--danger);">انتهت اللعبة بسبب إجابة خاطئة!</span>
                </div>
            </div>

            <div class="grid grid-2" style="gap: var(--spacing-md);">
                <button class="btn btn-secondary" id="backToStagesBtn">
                    <i class="fas fa-arrow-right"></i>
                    العودة للمراحل
                </button>
                <button class="btn btn-primary" id="shareResultBtn">
                    <i class="fas fa-share"></i>
                    مشاركة النتيجة
                </button>
            </div>
        </div>
    </div>

    <!-- نافذة التحدي اليومي -->
    <div class="modal" id="dailyChallengeModal">
        <div class="modal-content">
            <h2 style="font-size: var(--font-size-xl); margin-bottom: var(--spacing-lg); color: var(--accent);">
                <i class="fas fa-calendar-star"></i> التحدي اليومي
            </h2>

            <div style="text-align: center; margin-bottom: var(--spacing-xl);">
                <div style="font-size: var(--font-size-lg); margin-bottom: var(--spacing-md);">
                    <span id="dailyDate">اليوم</span>
                </div>
                
                <div style="background: rgba(255, 193, 7, 0.1); padding: var(--spacing-lg); border-radius: var(--border-radius-md); border: 2px solid var(--accent); margin-bottom: var(--spacing-lg);">
                    <div style="font-size: var(--font-size-sm); color: rgba(255, 255, 255, 0.7); margin-bottom: var(--spacing-sm);">
                        المهمة اليومية
                    </div>
                    <div style="font-size: var(--font-size-xl); font-weight: bold; color: var(--accent);">
                        أجب على 5 أسئلة صحيحة
                    </div>
                    <div style="font-size: var(--font-size-sm); color: rgba(255, 255, 255, 0.7); margin-top: var(--spacing-sm);">
                        الجائزة: 500 نقطة
                    </div>
                </div>

                <div style="margin-bottom: var(--spacing-lg);">
                    <div style="font-size: var(--font-size-sm); color: rgba(255, 255, 255, 0.7); margin-bottom: var(--spacing-xs);">
                        تقدمك اليوم
                    </div>
                    <div class="progress-bar">
                        <div class="progress-fill" id="dailyProgressBar" style="width: 0%;"></div>
                    </div>
                    <div style="font-size: var(--font-size-sm); color: var(--accent); margin-top: var(--spacing-xs);">
                        <span id="dailyProgress">0</span>/5 أسئلة
                    </div>
                </div>

                <div id="dailyReward" style="display: none; background: rgba(76, 175, 80, 0.1); padding: var(--spacing-md); border-radius: var(--border-radius-md); border: 2px solid var(--success); margin-bottom: var(--spacing-md);">
                    <i class="fas fa-gift" style="color: var(--success); margin-right: var(--spacing-sm);"></i>
                    <span style="color: var(--success);">لقد حصلت على مكافأة اليوم!</span>
                </div>
            </div>

            <div class="grid grid-2" style="gap: var(--spacing-md);">
                <button class="btn btn-secondary" id="closeDailyBtn">
                    <i class="fas fa-times"></i>
                    إغلاق
                </button>
                <button class="btn btn-primary" id="startDailyBtn">
                    <i class="fas fa-play"></i>
                    بدء التحدي
                </button>
            </div>
        </div>
    </div>

    <script>
        // ==============================
        // بيانات اللعبة الرئيسية
        // ==============================
        const gameData = {
            player: {
                name: "اللاعب",
                level: 1,
                xp: 0,
                xpToNextLevel: 1000,
                totalPoints: 0,
                gamesPlayed: 0,
                correctAnswers: 0,
                dailyChallenge: {
                    date: null,
                    completed: 0,
                    claimed: false
                },
                settings: {
                    sound: true,
                    difficulty: "medium",
                    soundEffects: true,
                    music: true,
                    questionsCount: 10
                },
                stagesProgress: Array(15).fill().map(() => ({
                    completed: false,
                    score: 0,
                    correctAnswers: 0,
                    unlocked: false
                })),
                currentStage: 0
            },
            currentGame: {
                questions: [],
                currentQuestion: 0,
                score: 0,
                timer: 30,
                timerInterval: null,
                selectedAnswer: null,
                lifelines: {
                    fiftyFifty: true,
                    hint: true,
                    skip: true,
                    audience: true
                },
                isDailyChallenge: false,
                currentStage: 0,
                startTime: null,
                timerTickPlaying: false,
                correctInGame: 0,
                totalQuestions: 10,
                gameLost: false
            },
            achievements: [
                { id: 1, name: "البداية", description: "أكمل أول مرحلة", icon: "fas fa-play", earned: false, shown: false },
                { id: 2, name: "المبتدئ", description: "أكمل 5 مراحل", icon: "fas fa-star", earned: false, shown: false },
                { id: 3, name: "المحترف", description: "أكمل 10 مراحل", icon: "fas fa-crown", earned: false, shown: false },
                { id: 4, name: "الخبير", description: "أكمل مرحلة بدون أخطاء", icon: "fas fa-trophy", earned: false, shown: false },
                { id: 5, name: "السريع", description: "أجب على سؤال في أقل من 5 ثوان", icon: "fas fa-bolt", earned: false, shown: false },
                { id: 6, name: "المدمن", description: "أكمل 5 مراحل متتالية", icon: "fas fa-gamepad", earned: false, shown: false },
                { id: 7, name: "المليونير", description: "اجمع 10000 نقطة", icon: "fas fa-coins", earned: false, shown: false },
                { id: 8, name: "المساعد", description: "استخدم جميع المساعدات في مرحلة واحدة", icon: "fas fa-hands-helping", earned: false, shown: false },
                { id: 9, name: "البارع", description: "أكمل 3 مراحل متتالية بدون أخطاء", icon: "fas fa-fire", earned: false, shown: false },
                { id: 10, name: "الأسطوري", description: "أكمل جميع المراحل (15 مرحلة)", icon: "fas fa-dragon", earned: false, shown: false },
                { id: 11, name: "الأسطورة", description: "أكمل 50 سؤالاً بشكل صحيح", icon: "fas fa-chess-king", earned: false, shown: false },
                { id: 12, name: "الإمبراطور", description: "أكمل جميع المراحل بدون أخطاء", icon: "fas fa-crown", earned: false, shown: false }
            ],
            rankings: [],
            questions: [
                // المرحلة 1
                { question: "من هو اللاعب الذي فاز بجائزة الكرة الذهبية 5 مرات؟", options: ["كريستيانو رونالدو", "ليونيل ميسي", "زيدان", "مارادونا"], correct: 1, category: "الجوائز", difficulty: "easy", hint: "لاعب أرجنتيني" },
                { question: "أي نادي فاز بدوري أبطال أوروبا 14 مرة؟", options: ["برشلونة", "بايرن ميونخ", "ريال مدريد", "ليفربول"], correct: 2, category: "الأندية", difficulty: "easy", hint: "النادي الملكي" },
                { question: "من هو أفضل هداف في تاريخ كأس العالم؟", options: ["بيليه", "رونالدو", "ميروسلاف كلوزه", "غارينشا"], correct: 2, category: "كأس العالم", difficulty: "medium", hint: "لاعب ألماني" },
                { question: "أي بلد فاز بكأس العالم 2022؟", options: ["الأرجنتين", "فرنسا", "البرازيل", "إنجلترا"], correct: 0, category: "كأس العالم", difficulty: "easy", hint: "فازت في قطر" },
                { question: "من هو المدرب الذي قاد ليفربول للفوز بدوري أبطال أوروبا 2019؟", options: ["بيب جوارديولا", "يورغن كلوب", "كارلو أنشيلوتي", "أنطونيو كونتي"], correct: 1, category: "المدربون", difficulty: "medium", hint: "مدرب ألماني" },
                { question: "أي نادي يلعب في ملعب الكامب نو؟", options: ["ريال مدريد", "برشلونة", "أتلتيكو مدريد", "فالنسيا"], correct: 1, category: "الأندية", difficulty: "easy", hint: "من إسبانيا" },
                { question: "من هو اللاعب المعروف بـ'الساحر'؟", options: ["رونالدينيو", "ميسي", "كريستيانو", "نيمار"], correct: 0, category: "اللاعبون", difficulty: "easy", hint: "برازيلي" },
                { question: "كم عدد اللاعبين في فريق كرة القدم؟", options: ["10", "11", "12", "9"], correct: 1, category: "عام", difficulty: "easy", hint: "رقم أساسي" },
                { question: "ما هي مدة الشوط في كرة القدم؟", options: ["40 دقيقة", "45 دقيقة", "50 دقيقة", "60 دقيقة"], correct: 1, category: "عام", difficulty: "easy", hint: "نصف ساعة تقريباً" },
                { question: "من هو حارس مرمى إيطاليا الشهير؟", options: ["بوفون", "كاسياس", "نوير", "تشيلسي"], correct: 0, category: "الحراس", difficulty: "easy", hint: "لاعب يوفنتوس" },
                // المرحلة 2
                { question: "من فاز بكأس العالم 2018؟", options: ["كرواتيا", "فرنسا", "بلجيكا", "إنجلترا"], correct: 1, category: "كأس العالم", difficulty: "medium", hint: "فاز على كرواتيا" },
                { question: "أي لاعب سجل الهدف الأسرع في تاريخ كأس العالم؟", options: ["هاكان شوكور", "رونالدو", "كلوزه", "ميسي"], correct: 0, category: "كأس العالم", difficulty: "hard", hint: "لاعب تركي" },
                { question: "من هو المدرب الأكثر فوزاً بدوري الأبطال؟", options: ["بيب جوارديولا", "كارلو أنشيلوتي", "أليكس فيرجسون", "بوب بيزلي"], correct: 1, category: "المدربون", difficulty: "hard", hint: "مدرب إيطالي" },
                { question: "أي نادي يلقب بـ'البارسا'؟", options: ["ريال مدريد", "برشلونة", "أتلتيكو", "إشبيلية"], correct: 1, category: "الأندية", difficulty: "easy", hint: "من كاتالونيا" },
                { question: "من هو اللاعب الذي سجل 5 أهداف في مباراة واحدة في دوري الأبطال؟", options: ["ميسي", "رونالدو", "ليفاندوفسكي", "جيزس"], correct: 2, category: "دوري الأبطال", difficulty: "hard", hint: "لاعب بولندي" },
                { question: "أي بلد فاز بكأس الأمم الأفريقية 2023؟", options: ["السنغال", "مصر", "ساحل العاج", "الكاميرون"], correct: 2, category: "كأس الأمم", difficulty: "medium", hint: "البلد المضيف" },
                { question: "من هو أفضل هداف في تاريخ الدوري الإنجليزي؟", options: ["آلان شيرر", "واين روني", "سيرجيو أغويرو", "تييري هنري"], correct: 0, category: "الدوري الإنجليزي", difficulty: "medium", hint: "لاعب نيوكاسل" },
                { question: "أي نادي فاز بالدوري الإيطالي 9 مرات متتالية؟", options: ["يوفنتوس", "إنتر ميلان", "ميلان", "روما"], correct: 0, category: "الدوري الإيطالي", difficulty: "medium", hint: "الغراندي" },
                { question: "من هو اللاعب الذي فاز بكأس العالم وهو لاعب ومدرب؟", options: ["بيليه", "ماريو زاغالو", "فرانز بيكنباور", "دييجو مارادونا"], correct: 2, category: "كأس العالم", difficulty: "hard", hint: "الألماني" },
                { question: "ما هو النادي المصري الأكثر فوزاً بدوري الأبطال الأفريقي؟", options: ["الأهلي", "الزمالك", "التعاون", "المصري"], correct: 0, category: "الأندية العربية", difficulty: "medium", hint: "النادي الأحمر" }
            ]
        };

        // ==============================
        // نظام PWA والتثبيت
        // ==============================
        let deferredPrompt;
        let isAppInstalled = false;
        let isStandalone = window.matchMedia('(display-mode: standalone)').matches || window.navigator.standalone === true;

        // ==============================
        // تهيئة اللعبة
        // ==============================
        function initGame() {
            // بدء تحميل محاكي
            simulateLoading();
            
            // تحميل البيانات المحفوظة
            loadSavedData();
            
            // تهيئة PWA
            initPWA();
            
            // إعداد الأحداث
            setupEventListeners();
            
            // تحديث العرض
            updateHomeScreen();
            updateRankings();
            updateAchievements();
            updateStagesScreen();
            
            // تهيئة الصوت
            initAudio();
            
            // التحقق من التحدي اليومي
            checkDailyChallenge();
            
            // التحقق من حالة الاتصال
            checkConnectionStatus();
            
            // تسجيل الخدمة العامل
            registerServiceWorker();
            
            // التحقق من التثبيت
            checkInstallStatus();
        }

        // ==============================
        // نظام PWA والتثبيت
        // ==============================
        function initPWA() {
            // التحقق مما إذا كان التطبيق مثبتاً بالفعل
            checkIfAppInstalled();
            
            // حدث عرض زر التثبيت
            window.addEventListener('beforeinstallprompt', (e) => {
                e.preventDefault();
                deferredPrompt = e;
                
                // إظهار زر التثبيت
                showInstallButton();
                
                // إظهار إشعار التثبيت
                showInstallNotification();
                
                // تحديث زر التثبيت في صفحة المطور
                updateInstallMainButton();
            });
            
            // حدث بعد التثبيت
            window.addEventListener('appinstalled', () => {
                isAppInstalled = true;
                console.log('🎉 تم تثبيت التطبيق بنجاح!');
                
                // إخفاء زر التثبيت العلوي
                document.getElementById('installBtn').style.display = 'none';
                document.getElementById('installNotification').classList.remove('show');
                
                // تحديث زر التثبيت في صفحة المطور
                updateInstallMainButton();
                
                // إظهار رسالة نجاح
                showMessage('✅ تم تثبيت اللعبة على هاتفك بنجاح!', true);
            });
            
            // التحقق من وضع العرض
            window.addEventListener('load', checkIfAppInstalled);
        }

        function checkIfAppInstalled() {
            if (window.matchMedia('(display-mode: standalone)').matches || 
                window.navigator.standalone === true) {
                isAppInstalled = true;
                isStandalone = true;
                console.log('التطبيق مثبت بالفعل');
                updateInstallMainButton();
            }
        }

        function showInstallButton() {
            // لا تظهر زر التثبيت إذا كان التطبيق مثبتاً بالفعل
            if (isAppInstalled || isStandalone) return;
            
            const installBtn = document.getElementById('installBtn');
            installBtn.style.display = 'flex';
            
            // إخفاء الزر تلقائياً بعد 30 ثانية
            setTimeout(() => {
                if (installBtn.style.display === 'flex' && !isAppInstalled) {
                    installBtn.style.display = 'none';
                }
            }, 30000);
        }

        function updateInstallMainButton() {
            const installBtn = document.getElementById('installMainBtn');
            const installText = document.getElementById('installBtnText');
            
            if (!installBtn) return;
            
            if (isAppInstalled || isStandalone) {
                installBtn.innerHTML = '<i class="fas fa-check-circle"></i><span>اللعبة مثبتة على هاتفك</span>';
                installBtn.classList.add('installed');
                installBtn.disabled = true;
            } else if (deferredPrompt) {
                installBtn.innerHTML = '<i class="fas fa-download"></i><span>تثبيت اللعبة على الهاتف</span>';
                installBtn.classList.remove('installed', 'installing');
                installBtn.disabled = false;
            } else {
                installBtn.innerHTML = '<i class="fas fa-info-circle"></i><span>المتصفح لا يدعم التثبيت</span>';
                installBtn.classList.remove('installed');
                installBtn.disabled = true;
            }
        }

        function showInstallNotification() {
            // لا تظهر الإشعار إذا كان التطبيق مثبتاً بالفعل
            if (isAppInstalled || isStandalone) return;
            
            // إخفاء الإشعار إذا كان المستخدم قد أغلقها سابقاً
            const notificationClosed = localStorage.getItem('installNotificationClosed');
            if (notificationClosed === 'true') return;
            
            setTimeout(() => {
                const notification = document.getElementById('installNotification');
                notification.classList.add('show');
                
                // إخفاء الإشعار تلقائياً بعد 10 ثوان
                setTimeout(() => {
                    if (notification.classList.contains('show')) {
                        notification.classList.remove('show');
                    }
                }, 10000);
            }, 5000);
        }

        function showInstallGuide() {
            const guide = document.getElementById('installGuide');
            guide.classList.add('show');
            
            // إخفاء الدليل تلقائياً بعد 20 ثانية
            setTimeout(() => {
                if (guide.classList.contains('show')) {
                    guide.style.animation = 'slideOutRight 0.5s ease';
                    setTimeout(() => {
                        guide.classList.remove('show');
                    }, 500);
                }
            }, 20000);
        }

        async function installApp() {
            if (!deferredPrompt) {
                showMessage('⚠️ متصفحك لا يدعم تثبيت التطبيقات', false);
                showInstallGuide();
                return;
            }
            
            const installBtn = document.getElementById('installMainBtn') || document.getElementById('installBtn');
            if (installBtn) {
                installBtn.innerHTML = '<i class="fas fa-spinner fa-spin"></i><span>جاري التثبيت...</span>';
                installBtn.classList.add('installing');
                installBtn.disabled = true;
            }
            
            try {
                deferredPrompt.prompt();
                const { outcome } = await deferredPrompt.userChoice;
                
                if (outcome === 'accepted') {
                    console.log('✅ تم قبول تثبيت التطبيق');
                    isAppInstalled = true;
                    showMessage('🎉 تم تثبيت اللعبة بنجاح!', true);
                } else {
                    console.log('❌ تم رفض تثبيت التطبيق');
                    showMessage('تم إلغاء التثبيت', false);
                }
                
                deferredPrompt = null;
                
                // تحديث زر التثبيت
                updateInstallMainButton();
                
            } catch (error) {
                console.error('❌ خطأ في التثبيت:', error);
                showMessage('حدث خطأ أثناء التثبيت', false);
                updateInstallMainButton();
            }
        }

        function checkInstallStatus() {
            setTimeout(() => {
                if (!isAppInstalled && !isStandalone) {
                    setTimeout(() => {
                        showInstallButton();
                    }, 3000);
                }
            }, 1000);
        }

        function registerServiceWorker() {
            if ('serviceWorker' in navigator) {
                // إنشاء service worker بسيط
                const swCode = `
                    const CACHE_NAME = 'golden-ball-v1';
                    const urlsToCache = [
                        '/',
                        '/index.html',
                        '/manifest.json'
                    ];

                    self.addEventListener('install', event => {
                        event.waitUntil(
                            caches.open(CACHE_NAME)
                                .then(cache => {
                                    return cache.addAll(urlsToCache);
                                })
                                .then(() => self.skipWaiting())
                        );
                    });

                    self.addEventListener('activate', event => {
                        event.waitUntil(
                            caches.keys().then(cacheNames => {
                                return Promise.all(
                                    cacheNames.map(cache => {
                                        if (cache !== CACHE_NAME) {
                                            return caches.delete(cache);
                                        }
                                    })
                                );
                            }).then(() => self.clients.claim())
                        );
                    });

                    self.addEventListener('fetch', event => {
                        event.respondWith(
                            caches.match(event.request)
                                .then(response => {
                                    if (response) {
                                        return response;
                                    }
                                    return fetch(event.request);
                                })
                        );
                    });

                    self.addEventListener('message', event => {
                        if (event.data.action === 'skipWaiting') {
                            self.skipWaiting();
                        }
                    });
                `;
                
                // إنشاء blob من كود service worker
                const blob = new Blob([swCode], { type: 'application/javascript' });
                const swUrl = URL.createObjectURL(blob);
                
                navigator.serviceWorker.register(swUrl)
                    .then(registration => {
                        console.log('✅ Service Worker مسجل:', registration.scope);
                        
                        // التحقق من التحديثات
                        registration.addEventListener('updatefound', () => {
                            const newWorker = registration.installing;
                            newWorker.addEventListener('statechange', () => {
                                if (newWorker.state === 'installed' && navigator.serviceWorker.controller) {
                                    showUpdateNotification();
                                }
                            });
                        });
                    })
                    .catch(error => {
                        console.log('❌ فشل تسجيل Service Worker:', error);
                    });
            }
        }

        function showUpdateNotification() {
            const updateBtn = document.getElementById('updateBtn');
            updateBtn.style.display = 'flex';
            
            updateBtn.addEventListener('click', () => {
                if ('serviceWorker' in navigator) {
                    navigator.serviceWorker.ready.then(registration => {
                        if (registration.waiting) {
                            registration.waiting.postMessage({ action: 'skipWaiting' });
                        }
                    });
                }
                
                setTimeout(() => {
                    window.location.reload();
                }, 100);
            });
        }

        // ==============================
        // إدارة حالة الاتصال
        // ==============================
        function checkConnectionStatus() {
            const offlineMessage = document.getElementById('offlineMessage');
            
            if (!navigator.onLine) {
                offlineMessage.classList.add('show');
                showMessage("اللعبة تعمل بدون إنترنت ✅", true);
            }
            
            window.addEventListener('online', () => {
                offlineMessage.classList.remove('show');
                showMessage("تم استعادة الاتصال بالإنترنت", true);
            });
            
            window.addEventListener('offline', () => {
                offlineMessage.classList.add('show');
                showMessage("أنت الآن في وضع عدم الاتصال", false);
            });
        }

        // ==============================
        // محاكاة تحميل مع شريط تقدم
        // ==============================
        function simulateLoading() {
            const loadingBar = document.getElementById('loadingBar');
            const loadingPercent = document.getElementById('loadingPercent');
            let progress = 0;
            
            const interval = setInterval(() => {
                progress += Math.random() * 15;
                if (progress >= 100) {
                    progress = 100;
                    clearInterval(interval);
                    
                    // إخفاء شاشة التحميل بعد اكتمال التحميل
                    setTimeout(() => {
                        document.getElementById('loadingScreen').classList.add('hidden');
                        
                        // إظهار شعار الترحيب بعد إخفاء شاشة التحميل
                        setTimeout(() => {
                            showWelcomeBanner();
                        }, 300);
                    }, 500);
                }
                
                loadingBar.style.width = `${progress}%`;
                loadingPercent.textContent = `${Math.round(progress)}%`;
            }, 200);
        }

        // ==============================
        // نظام حفظ البيانات
        // ==============================
        function loadSavedData() {
            const savedData = localStorage.getItem('goldenBallChallenge');
            if (savedData) {
                try {
                    const parsed = JSON.parse(savedData);
                    if (parsed.player) {
                        gameData.player = { 
                            ...gameData.player, 
                            ...parsed.player,
                            stagesProgress: parsed.player.stagesProgress || gameData.player.stagesProgress
                        };
                    }
                    if (parsed.achievements) gameData.achievements = parsed.achievements;
                    if (parsed.rankings) gameData.rankings = parsed.rankings;
                    
                    // تحديث واجهة الإعدادات
                    document.getElementById('playerNameInput').value = gameData.player.name;
                    document.getElementById('difficultySelect').value = gameData.player.settings.difficulty;
                    document.getElementById('questionsCountSelect').value = gameData.player.settings.questionsCount;
                    document.getElementById('soundToggle').checked = gameData.player.settings.sound;
                    
                    // تحديث زر الصوت
                    updateSoundButton();
                } catch (e) {
                    console.log("خطأ في تحميل البيانات المحفوظة");
                }
            }
            
            // إذا لم تكن هناك بيانات ترتيب، إنشاء بيانات افتراضية
            if (gameData.rankings.length === 0) {
                gameData.rankings = [
                    { name: "محمد", points: 52000, level: 15, games: 42, correct: 378 },
                    { name: "أحمد", points: 10400, level: 8, games: 25, correct: 192 },
                    { name: "خالد", points: 1500, level: 3, games: 8, correct: 65 },
                    { name: "سعيد", points: 3300, level: 5, games: 15, correct: 112 },
                    { name: "فهد", points: 0, level: 1, games: 1, correct: 3 },
                    { name: "ناصر", points: 7800, level: 7, games: 20, correct: 156 },
                    { name: "بدر", points: 12500, level: 10, games: 30, correct: 245 },
                    { name: "طلال", points: 9200, level: 9, games: 28, correct: 210 }
                ];
            }
            
            // فتح المرحلة الأولى إذا لم تكن هناك بيانات مراحل
            if (gameData.player.stagesProgress[0] && !gameData.player.stagesProgress[0].unlocked) {
                gameData.player.stagesProgress[0].unlocked = true;
            }
        }

        function saveGameData() {
            const data = {
                player: gameData.player,
                achievements: gameData.achievements,
                rankings: gameData.rankings
            };
            localStorage.setItem('goldenBallChallenge', JSON.stringify(data));
        }

        // ==============================
        // إدارة الصوت
        // ==============================
        function initAudio() {
            updateSoundButton();
        }

        function updateSoundButton() {
            const soundBtn = document.getElementById('soundBtn');
            const soundIcon = soundBtn.querySelector('i');
            
            if (gameData.player.settings.sound) {
                soundIcon.className = 'fas fa-volume-up';
                soundBtn.classList.remove('sound-off');
            } else {
                soundIcon.className = 'fas fa-volume-mute';
                soundBtn.classList.add('sound-off');
            }
        }

        // ==============================
        // شعار الترحيب الحديث
        // ==============================
        function showWelcomeBanner() {
            const banner = document.getElementById('welcomeBanner');
            
            setTimeout(() => {
                banner.classList.add('show');
                
                setTimeout(() => {
                    if (banner.classList.contains('show')) {
                        hideWelcomeBanner();
                    }
                }, 5000);
            }, 300);
        }

        function hideWelcomeBanner() {
            const banner = document.getElementById('welcomeBanner');
            banner.classList.remove('show');
            banner.classList.add('hide');
            
            setTimeout(() => {
                banner.classList.remove('hide');
            }, 600);
        }

        // ==============================
        // إدارة الشاشات
        // ==============================
        function switchScreen(screenId) {
            // إخفاء جميع الشاشات
            document.querySelectorAll('.game-screen').forEach(screen => {
                screen.classList.remove('active');
            });
            
            // إظهار الشاشة المطلوبة
            const targetScreen = document.getElementById(screenId);
            if (targetScreen) {
                targetScreen.classList.add('active');
                
                // تحديث محتوى الشاشات المختلفة
                if (screenId === 'homeScreen') {
                    updateHomeScreen();
                } else if (screenId === 'stagesScreen') {
                    updateStagesScreen();
                } else if (screenId === 'rankingScreen') {
                    updateRankings();
                } else if (screenId === 'achievementsScreen') {
                    updateAchievements();
                } else if (screenId === 'designerScreen') {
                    updateInstallMainButton();
                }
            }
            
            // تحديث التنقل السفلي
            document.querySelectorAll('.nav-item').forEach(nav => {
                nav.classList.remove('active');
                if (nav.getAttribute('data-screen') === screenId) {
                    nav.classList.add('active');
                }
            });
        }

        // ==============================
        // تحديث شاشة المراحل
        // ==============================
        function updateStagesScreen() {
            const stagesGrid = document.getElementById('stagesGrid');
            stagesGrid.innerHTML = '';
            
            let completedStages = 0;
            
            // إنشاء بطاقات المراحل
            for (let i = 0; i < 15; i++) {
                const stage = gameData.player.stagesProgress[i] || {
                    completed: false,
                    score: 0,
                    correctAnswers: 0,
                    unlocked: i === 0
                };
                
                if (!gameData.player.stagesProgress[i]) {
                    gameData.player.stagesProgress[i] = stage;
                }
                
                if (stage.completed) completedStages++;
                
                // فتح المرحلة التالية إذا تم إكمال المرحلة الحالية
                if (stage.completed && i < 14) {
                    gameData.player.stagesProgress[i + 1].unlocked = true;
                }
                
                const stageCard = document.createElement('div');
                let cardClass = 'stage-card';
                
                if (!stage.unlocked) {
                    cardClass += ' locked';
                } else if (stage.completed) {
                    cardClass += ' completed';
                } else if (stage.unlocked && !stage.completed) {
                    cardClass += ' current';
                }
                
                stageCard.className = cardClass;
                stageCard.dataset.stage = i;
                
                if (stage.unlocked && !stage.completed) {
                    stageCard.addEventListener('click', () => startStage(i));
                } else if (stage.unlocked && stage.completed) {
                    stageCard.addEventListener('click', () => replayStage(i));
                }
                
                stageCard.innerHTML = `
                    ${stage.completed ? `<div class="stage-progress">${stage.score}</div>` : ''}
                    <div class="stage-number">${i + 1}</div>
                    <div class="stage-info">
                        ${stage.completed ? 'مكتملة' : stage.unlocked ? 'جاهزة' : 'مقفلة'}
                    </div>
                    ${stage.completed ? `<div class="stage-info" style="margin-top: 4px; font-size: 0.7rem;">${stage.correctAnswers}/10</div>` : ''}
                `;
                
                stagesGrid.appendChild(stageCard);
            }
            
            // تحديث التقدم العام
            const progressPercent = (completedStages / 15) * 100;
            document.getElementById('overallProgressBar').style.width = `${progressPercent}%`;
            document.getElementById('completedStages').textContent = completedStages;
        }

        // ==============================
        // نظام اللعبة
        // ==============================
        function startStage(stageIndex) {
            // إعادة تعيين حالة اللعبة
            gameData.currentGame = {
                questions: [],
                currentQuestion: 0,
                score: 0,
                timer: 30,
                timerInterval: null,
                selectedAnswer: null,
                lifelines: {
                    fiftyFifty: true,
                    hint: true,
                    skip: true,
                    audience: true
                },
                isDailyChallenge: false,
                currentStage: stageIndex,
                startTime: Date.now(),
                timerTickPlaying: false,
                correctInGame: 0,
                totalQuestions: 10,
                gameLost: false
            };
            
            // تحديث عرض عدد الأسئلة
            document.getElementById('totalQuestions').textContent = gameData.currentGame.totalQuestions;
            
            // توليد أسئلة المرحلة
            generateStageQuestions(stageIndex);
            
            // الانتقال إلى شاشة اللعبة
            switchScreen('gameScreen');
            
            // تحميل أول سؤال
            loadQuestion();
            
            // بدء المؤقت
            startTimer();
            
            // تحديث أزرار المساعدات
            updateLifelines();
        }

        function replayStage(stageIndex) {
            if (confirm("هل تريد إعادة لعب هذه المرحلة؟ النتيجة السابقة سيتم استبدالها بالنتيجة الجديدة.")) {
                startStage(stageIndex);
            }
        }

        function generateStageQuestions(stageIndex) {
            // في هذه النسخة المبسطة، نستخدم نفس الأسئلة لكل المراحل
            // في النسخة الكاملة، يمكن تقسيم 150 سؤال على 15 مرحلة
            const allQuestions = [...gameData.questions];
            const shuffled = allQuestions.sort(() => Math.random() - 0.5);
            gameData.currentGame.questions = shuffled.slice(0, 10);
        }

        function loadQuestion() {
            const q = gameData.currentGame.questions[gameData.currentGame.currentQuestion];
            if (!q) return;
            
            // تحديث واجهة السؤال
            document.getElementById('questionText').textContent = q.question;
            document.getElementById('questionCategory').textContent = q.category;
            document.getElementById('currentQuestionNum').textContent = gameData.currentGame.currentQuestion + 1;
            
            // تحديث شريط التقدم
            const progress = ((gameData.currentGame.currentQuestion) / gameData.currentGame.questions.length) * 100;
            document.getElementById('questionProgressBar').style.width = `${progress}%`;
            
            // إعادة تعيين الخيارات
            const optionsGrid = document.getElementById('optionsGrid');
            optionsGrid.innerHTML = '';
            
            const letters = ['أ', 'ب', 'ج', 'د'];
            
            // إضافة الخيارات
            q.options.forEach((option, index) => {
                const optionItem = document.createElement('div');
                optionItem.className = 'option-item';
                optionItem.dataset.index = index;
                
                optionItem.innerHTML = `
                    <span class="option-letter">${letters[index]}</span>
                    <span class="option-content">${option}</span>
                `;
                
                optionItem.addEventListener('click', () => selectAnswer(index));
                optionsGrid.appendChild(optionItem);
            });
            
            // إعادة تعيين حالة الإجابة
            gameData.currentGame.selectedAnswer = null;
            document.getElementById('submitAnswerBtn').disabled = true;
            
            // إعادة تعيين المؤقت
            gameData.currentGame.timer = 30;
            document.getElementById('timerDisplay').textContent = gameData.currentGame.timer;
            document.getElementById('timerDisplay').className = 'timer';
            
            // تحديث عرض المؤقت
            updateTimerDisplay();
        }

        function startTimer() {
            clearInterval(gameData.currentGame.timerInterval);
            
            gameData.currentGame.timerInterval = setInterval(() => {
                gameData.currentGame.timer--;
                document.getElementById('timerDisplay').textContent = gameData.currentGame.timer;
                
                updateTimerDisplay();
                
                if (gameData.currentGame.timer <= 10) {
                    document.getElementById('timerDisplay').classList.add('danger');
                }
                
                if (gameData.currentGame.timer <= 0) {
                    clearInterval(gameData.currentGame.timerInterval);
                    handleTimeout();
                }
            }, 1000);
        }

        function updateTimerDisplay() {
            const timerContainer = document.querySelector('.timer-container');
            const percentage = (gameData.currentGame.timer / 30) * 100;
            timerContainer.style.setProperty('--timer-width', `${percentage}%`);
        }

        function handleTimeout() {
            const q = gameData.currentGame.questions[gameData.currentGame.currentQuestion];
            showMessage("انتهى الوقت! لقد خسرت!", false);
            
            // إظهار الإجابة الصحيحة
            document.querySelectorAll('.option-item').forEach((btn) => {
                const index = parseInt(btn.dataset.index);
                if (index === q.correct) {
                    btn.classList.add('correct');
                }
                btn.style.pointerEvents = 'none';
            });
            
            gameData.currentGame.gameLost = true;
            setTimeout(() => {
                endGame(true);
            }, 2000);
        }

        function selectAnswer(index) {
            // إلغاء تحديد جميع الخيارات
            document.querySelectorAll('.option-item').forEach(btn => {
                btn.classList.remove('selected');
            });
            
            // تحديد الخيار المحدد
            const selectedBtn = document.querySelector(`.option-item[data-index="${index}"]`);
            if (selectedBtn) {
                selectedBtn.classList.add('selected');
            }
            
            gameData.currentGame.selectedAnswer = index;
            document.getElementById('submitAnswerBtn').disabled = false;
        }

        function submitAnswer() {
            if (gameData.currentGame.selectedAnswer === null) {
                showMessage("الرجاء اختيار إجابة!", false);
                return;
            }
            
            const q = gameData.currentGame.questions[gameData.currentGame.currentQuestion];
            const isCorrect = gameData.currentGame.selectedAnswer === q.correct;
            
            // إظهار الإجابة الصحيحة والخاطئة
            document.querySelectorAll('.option-item').forEach((btn) => {
                const index = parseInt(btn.dataset.index);
                if (index === q.correct) {
                    btn.classList.add('correct');
                } else if (index === gameData.currentGame.selectedAnswer && !isCorrect) {
                    btn.classList.add('wrong');
                }
                btn.style.pointerEvents = 'none';
            });
            
            clearInterval(gameData.currentGame.timerInterval);
            
            if (isCorrect) {
                // حساب النقاط
                let points = 100;
                if (gameData.currentGame.timer > 20) points += 50;
                if (gameData.player.settings.difficulty === 'hard') points *= 1.5;
                if (gameData.player.settings.difficulty === 'medium') points *= 1.2;
                
                gameData.currentGame.score += Math.round(points);
                gameData.player.correctAnswers++;
                gameData.currentGame.correctInGame++;
                
                showMessage("إجابة صحيحة! +" + Math.round(points) + " نقطة", true);
                
                setTimeout(() => {
                    nextQuestion();
                }, 2000);
            } else {
                const letters = ['أ', 'ب', 'ج', 'د'];
                showMessage(`إجابة خاطئة! الإجابة الصحيحة: ${letters[q.correct]}`, false);
                
                gameData.currentGame.gameLost = true;
                setTimeout(() => {
                    endGame(true);
                }, 2000);
            }
        }

        function nextQuestion() {
            gameData.currentGame.currentQuestion++;
            
            if (gameData.currentGame.currentQuestion < gameData.currentGame.questions.length) {
                loadQuestion();
                startTimer();
                updateLifelines();
            } else {
                endGame(false);
            }
        }

        function endGame(lost = false) {
            // تحديث إحصائيات اللاعب
            gameData.player.gamesPlayed++;
            gameData.player.totalPoints += gameData.currentGame.score;
            gameData.player.xp += gameData.currentGame.score;
            
            // تحديث تقدم المرحلة
            const stageIndex = gameData.currentGame.currentStage;
            if (!lost) {
                gameData.player.stagesProgress[stageIndex].completed = true;
                gameData.player.stagesProgress[stageIndex].score = gameData.currentGame.score;
                gameData.player.stagesProgress[stageIndex].correctAnswers = gameData.currentGame.correctInGame;
                
                // فتح المرحلة التالية
                if (stageIndex < 14) {
                    gameData.player.stagesProgress[stageIndex + 1].unlocked = true;
                }
            }
            
            // التحقق من ترقية المستوى
            if (!lost) {
                const oldLevel = gameData.player.level;
                while (gameData.player.xp >= gameData.player.xpToNextLevel) {
                    gameData.player.xp -= gameData.player.xpToNextLevel;
                    gameData.player.level++;
                    gameData.player.xpToNextLevel = Math.round(gameData.player.xpToNextLevel * 1.5);
                }
            }
            
            // التحقق من الإنجازات
            checkAchievements();
            
            // تحديث الترتيب
            updatePlayerRanking();
            
            // حفظ البيانات
            saveGameData();
            
            // عرض نتائج اللعبة
            showGameResult(lost);
        }

        function showGameResult(lost = false) {
            const stageIndex = gameData.currentGame.currentStage;
            const stageNumber = stageIndex + 1;
            
            if (lost) {
                document.getElementById('resultTitle').innerHTML = '<i class="fas fa-times-circle"></i> لقد خسرت!';
                document.getElementById('resultMessage').textContent = `للأسف، لقد أجبت إجابة خاطئة في المرحلة ${stageNumber}!`;
                document.getElementById('lostGame').style.display = 'block';
                document.getElementById('newAchievement').style.display = 'none';
            } else {
                const perfectStage = gameData.currentGame.correctInGame === gameData.currentGame.totalQuestions;
                const levelUp = gameData.player.level > 1;
                
                document.getElementById('resultTitle').innerHTML = perfectStage ? 
                    '<i class="fas fa-crown"></i> أداء مذهل!' : 
                    levelUp ? '<i class="fas fa-trophy"></i> مستوى جديد!' : 
                    '<i class="fas fa-star"></i> تهانينا!';
                
                document.getElementById('resultMessage').textContent = perfectStage ?
                    `مذهل! لقد أكملت المرحلة ${stageNumber} بنتيجة مثالية!` :
                    levelUp ?
                    `مبروك! أكملت المرحلة ${stageNumber} ووصلت للمستوى ${gameData.player.level}!` :
                    `أحسنت! لقد أكملت المرحلة ${stageNumber} بنجاح.`;
                
                document.getElementById('lostGame').style.display = 'none';
                
                // التحقق من الإنجازات الجديدة
                const newAchievements = gameData.achievements.filter(a => a.earned && !a.shown);
                if (newAchievements.length > 0) {
                    document.getElementById('achievementText').textContent = `إنجاز جديد: ${newAchievements[0].name}`;
                    document.getElementById('newAchievement').style.display = 'block';
                    newAchievements[0].shown = true;
                } else {
                    document.getElementById('newAchievement').style.display = 'none';
                }
            }
            
            document.getElementById('resultPoints').textContent = gameData.currentGame.score;
            document.getElementById('correctAnswersCount').textContent = gameData.currentGame.correctInGame;
            document.getElementById('totalQuestionsCount').textContent = gameData.currentGame.totalQuestions;
            
            // تحديث شريط التقدم في المستوى
            const xpPercent = (gameData.player.xp / gameData.player.xpToNextLevel) * 100;
            document.getElementById('levelProgressBar').style.width = `${xpPercent}%`;
            document.getElementById('currentLevelResult').textContent = gameData.player.level;
            
            document.getElementById('resultModal').classList.add('active');
        }

        // ==============================
        // المساعدات
        // ==============================
        function updateLifelines() {
            const lifelines = gameData.currentGame.lifelines;
            document.getElementById('lifeline50').disabled = !lifelines.fiftyFifty;
            document.getElementById('lifelineHint').disabled = !lifelines.hint;
            document.getElementById('lifelineSkip').disabled = !lifelines.skip;
            document.getElementById('lifelineAudience').disabled = !lifelines.audience;
        }

        function useFiftyFifty() {
            if (!gameData.currentGame.lifelines.fiftyFifty) return;
            
            const q = gameData.currentGame.questions[gameData.currentGame.currentQuestion];
            const wrongOptions = [];
            
            q.options.forEach((option, index) => {
                if (index !== q.correct) {
                    wrongOptions.push(index);
                }
            });
            
            const remove1 = wrongOptions[Math.floor(Math.random() * wrongOptions.length)];
            const remove2 = wrongOptions.filter(i => i !== remove1)[Math.floor(Math.random() * (wrongOptions.length - 1))];
            
            document.querySelectorAll('.option-item').forEach((btn) => {
                const index = parseInt(btn.dataset.index);
                if (index === remove1 || index === remove2) {
                    btn.style.opacity = '0.3';
                    btn.style.pointerEvents = 'none';
                }
            });
            
            gameData.currentGame.lifelines.fiftyFifty = false;
            updateLifelines();
        }

        function useHint() {
            if (!gameData.currentGame.lifelines.hint) return;
            
            const q = gameData.currentGame.questions[gameData.currentGame.currentQuestion];
            showMessage(`💡 تلميح: ${q.hint}`, true);
            
            gameData.currentGame.lifelines.hint = false;
            updateLifelines();
        }

        function useSkip() {
            if (!gameData.currentGame.lifelines.skip) return;
            
            gameData.currentGame.currentQuestion++;
            if (gameData.currentGame.currentQuestion < gameData.currentGame.questions.length) {
                loadQuestion();
                startTimer();
                updateLifelines();
            } else {
                endGame(false);
            }
            
            gameData.currentGame.lifelines.skip = false;
            updateLifelines();
        }

        function useAudience() {
            if (!gameData.currentGame.lifelines.audience) return;
            
            const q = gameData.currentGame.questions[gameData.currentGame.currentQuestion];
            const letters = ['أ', 'ب', 'ج', 'د'];
            
            let percentages = [0, 0, 0, 0];
            const correctPercentage = 60 + Math.floor(Math.random() * 30);
            percentages[q.correct] = correctPercentage;
            
            let remaining = 100 - correctPercentage;
            const wrongOptions = [];
            
            q.options.forEach((option, index) => {
                if (index !== q.correct) {
                    wrongOptions.push(index);
                }
            });
            
            wrongOptions.forEach((index, i) => {
                if (i === wrongOptions.length - 1) {
                    percentages[index] = remaining;
                } else {
                    const portion = Math.floor(Math.random() * remaining * 0.7);
                    percentages[index] = portion;
                    remaining -= portion;
                }
            });
            
            let resultText = "📊 تصويت الجمهور:\n\n";
            percentages.forEach((p, i) => {
                resultText += `${letters[i]}: ${p}%\n`;
            });
            
            showMessage(resultText, true);
            
            gameData.currentGame.lifelines.audience = false;
            updateLifelines();
        }

        // ==============================
        // تحديث الواجهات
        // ==============================
        function updateHomeScreen() {
            document.getElementById('playerName').textContent = gameData.player.name;
            document.getElementById('playerLevel').textContent = gameData.player.level;
            document.getElementById('playerPoints').textContent = gameData.player.totalPoints.toLocaleString();
            
            // حساب الترتيب
            const sortedRankings = [...gameData.rankings].sort((a, b) => b.points - a.points);
            const playerRank = sortedRankings.findIndex(p => p.name === gameData.player.name) + 1;
            document.getElementById('playerRank').textContent = playerRank > 0 ? `#${playerRank}` : '#--';
            
            // تحديث قائمة المتصدرين المصغرة
            updateHomeRankings();
        }

        function updateHomeRankings() {
            const container = document.getElementById('homeRankingList');
            container.innerHTML = '';
            
            const top5 = [...gameData.rankings].sort((a, b) => b.points - a.points).slice(0, 5);
            
            top5.forEach((player, index) => {
                const item = document.createElement('div');
                item.className = `ranking-item ${player.name === gameData.player.name ? 'current' : ''}`;
                
                item.innerHTML = `
                    <div class="rank-number ${index < 3 ? 'top-3' : ''}">${index + 1}</div>
                    <div class="player-info">
                        <div class="player-name">${player.name}</div>
                        <div class="player-stats">
                            <span class="stat">المستوى ${player.level}</span>
                            <span class="stat">${player.points.toLocaleString()} نقطة</span>
                        </div>
                    </div>
                `;
                
                container.appendChild(item);
            });
        }

        function updateRankings(tab = 'global') {
            const container = document.getElementById('rankingListContent');
            container.innerHTML = '';
            
            let sortedRankings = [...gameData.rankings];
            
            if (tab === 'weekly') {
                sortedRankings = sortedRankings.map(p => ({
                    ...p,
                    points: Math.floor(p.points * 0.3 + Math.random() * 1000)
                })).sort((a, b) => b.points - a.points);
            } else if (tab === 'monthly') {
                sortedRankings = sortedRankings.map(p => ({
                    ...p,
                    points: Math.floor(p.points * 0.5 + Math.random() * 2000)
                })).sort((a, b) => b.points - a.points);
            }
            
            sortedRankings.sort((a, b) => b.points - a.points);
            
            sortedRankings.slice(0, 10).forEach((player, index) => {
                const item = document.createElement('div');
                item.className = `ranking-item ${player.name === gameData.player.name ? 'current' : ''}`;
                
                item.innerHTML = `
                    <div class="rank-number ${index < 3 ? 'top-3' : ''}">${index + 1}</div>
                    <div class="player-info">
                        <div class="player-name">${player.name}</div>
                        <div class="player-stats">
                            <span class="stat">المستوى ${player.level}</span>
                            <span class="stat">${player.points.toLocaleString()} نقطة</span>
                        </div>
                    </div>
                `;
                
                container.appendChild(item);
            });
        }

        function updateAchievements() {
            const container = document.getElementById('achievementsGrid');
            container.innerHTML = '';
            
            const completed = gameData.achievements.filter(a => a.earned).length;
            document.getElementById('achievementsCompleted').textContent = completed;
            document.getElementById('achievementsTotal').textContent = gameData.achievements.length;
            
            gameData.achievements.forEach(achievement => {
                const card = document.createElement('div');
                card.className = `achievement-card ${achievement.earned ? '' : 'locked'}`;
                
                card.innerHTML = `
                    <div class="achievement-icon">
                        <i class="${achievement.icon}"></i>
                    </div>
                    <div style="margin-top: var(--spacing-sm);">
                        <div style="font-weight: 600; font-size: var(--font-size-base);">${achievement.name}</div>
                        <div style="font-size: var(--font-size-xs); color: rgba(255, 255, 255, 0.7); margin-top: 4px;">${achievement.description}</div>
                    </div>
                `;
                
                container.appendChild(card);
            });
        }

        function updatePlayerRanking() {
            const playerIndex = gameData.rankings.findIndex(p => p.name === gameData.player.name);
            
            if (playerIndex >= 0) {
                gameData.rankings[playerIndex] = {
                    name: gameData.player.name,
                    points: gameData.player.totalPoints,
                    level: gameData.player.level,
                    games: gameData.player.gamesPlayed,
                    correct: gameData.player.correctAnswers
                };
            } else {
                gameData.rankings.push({
                    name: gameData.player.name,
                    points: gameData.player.totalPoints,
                    level: gameData.player.level,
                    games: gameData.player.gamesPlayed,
                    correct: gameData.player.correctAnswers
                });
            }
            
            saveGameData();
        }

        function checkDailyChallenge() {
            const today = new Date().toDateString();
            
            if (gameData.player.dailyChallenge.date !== today) {
                gameData.player.dailyChallenge = {
                    date: today,
                    completed: 0,
                    claimed: false
                };
                saveGameData();
            }
        }

        function updateDailyChallenge() {
            const dailyDate = document.getElementById('dailyDate');
            const dailyProgress = document.getElementById('dailyProgress');
            const dailyProgressBar = document.getElementById('dailyProgressBar');
            const dailyReward = document.getElementById('dailyReward');
            
            const options = { weekday: 'long', day: 'numeric', month: 'long' };
            dailyDate.textContent = `تحدي ${new Date().toLocaleDateString('ar-SA', options)}`;
            
            dailyProgress.textContent = gameData.player.dailyChallenge.completed;
            const progressPercent = (gameData.player.dailyChallenge.completed / 5) * 100;
            dailyProgressBar.style.width = `${progressPercent}%`;
            
            if (gameData.player.dailyChallenge.completed >= 5 && !gameData.player.dailyChallenge.claimed) {
                dailyReward.style.display = 'block';
            } else {
                dailyReward.style.display = 'none';
            }
        }

        // ==============================
        // نظام الإنجازات
        // ==============================
        function checkAchievements() {
            // الإنجاز 1: أكمل أول مرحلة
            if (!gameData.achievements[0].earned && gameData.player.stagesProgress.some(s => s.completed)) {
                gameData.achievements[0].earned = true;
            }
            
            // الإنجاز 2: أكمل 5 مراحل
            const completedStages = gameData.player.stagesProgress.filter(s => s.completed).length;
            if (!gameData.achievements[1].earned && completedStages >= 5) {
                gameData.achievements[1].earned = true;
            }
            
            // الإنجاز 3: أكمل 10 مراحل
            if (!gameData.achievements[2].earned && completedStages >= 10) {
                gameData.achievements[2].earned = true;
            }
            
            // الإنجاز 4: أكمل مرحلة بدون أخطاء
            if (!gameData.achievements[3].earned && gameData.currentGame.correctInGame === gameData.currentGame.totalQuestions && !gameData.currentGame.gameLost) {
                gameData.achievements[3].earned = true;
            }
        }

        // ==============================
        // وظائف مساعدة
        // ==============================
        function showMessage(message, isSuccess) {
            const messageDiv = document.createElement('div');
            messageDiv.style.cssText = `
                position: fixed;
                top: 50%;
                left: 50%;
                transform: translate(-50%, -50%);
                background: ${isSuccess ? 'rgba(76, 175, 80, 0.9)' : 'rgba(244, 67, 54, 0.9)'};
                color: white;
                padding: var(--spacing-lg) var(--spacing-xl);
                border-radius: var(--border-radius-md);
                font-size: var(--font-size-lg);
                font-weight: bold;
                z-index: 1000;
                animation: fadeInOut 2s ease;
                text-align: center;
                max-width: 90%;
                backdrop-filter: blur(10px);
                white-space: pre-line;
            `;
            
            messageDiv.textContent = message;
            document.body.appendChild(messageDiv);
            
            setTimeout(() => {
                messageDiv.remove();
            }, 2000);
        }

        function createConfetti() {
            const colors = ['#ffc107', '#2196f3', '#4caf50', '#f44336', '#9c27b0'];
            
            for (let i = 0; i < 50; i++) {
                setTimeout(() => {
                    const confetti = document.createElement('div');
                    confetti.className = 'confetti';
                    confetti.style.backgroundColor = colors[Math.floor(Math.random() * colors.length)];
                    confetti.style.left = Math.random() * 100 + 'vw';
                    confetti.style.width = Math.random() * 20 + 5 + 'px';
                    confetti.style.height = Math.random() * 20 + 5 + 'px';
                    
                    document.body.appendChild(confetti);
                    
                    const animation = confetti.animate([
                        { transform: 'translateY(-100px) rotate(0deg)', opacity: 1 },
                        { transform: `translateY(${window.innerHeight}px) rotate(${Math.random() * 720}deg)`, opacity: 0 }
                    ], {
                        duration: Math.random() * 3000 + 2000,
                        easing: 'cubic-bezier(0.215, 0.61, 0.355, 1)'
                    });
                    
                    animation.onfinish = () => confetti.remove();
                }, i * 50);
            }
        }

        // ==============================
        // إعداد الأحداث
        // ==============================
        function setupEventListeners() {
            // التنقل السفلي
            document.querySelectorAll('.nav-item').forEach(item => {
                item.addEventListener('click', (e) => {
                    e.preventDefault();
                    const screen = item.getAttribute('data-screen');
                    switchScreen(screen);
                });
            });

            // زر تثبيت التطبيق العلوي
            document.getElementById('installBtn').addEventListener('click', installApp);

            // زر تثبيت التطبيق الرئيسي في صفحة المطور
            document.getElementById('installMainBtn').addEventListener('click', installApp);

            // زر تحديث التطبيق
            document.getElementById('updateBtn').addEventListener('click', () => {
                if ('serviceWorker' in navigator) {
                    navigator.serviceWorker.ready.then(registration => {
                        if (registration.waiting) {
                            registration.waiting.postMessage({ action: 'skipWaiting' });
                        }
                    });
                }
                window.location.reload();
            });

            // إغلاق إشعار التثبيت
            document.getElementById('closeNotification').addEventListener('click', () => {
                document.getElementById('installNotification').classList.remove('show');
                localStorage.setItem('installNotificationClosed', 'true');
            });

            // إغلاق دليل التثبيت
            document.getElementById('closeGuide').addEventListener('click', () => {
                const guide = document.getElementById('installGuide');
                guide.style.animation = 'slideOutRight 0.5s ease';
                setTimeout(() => {
                    guide.classList.remove('show');
                }, 500);
            });

            // تثبيت من الدليل
            document.getElementById('installFromGuide').addEventListener('click', installApp);

            // الشاشة الرئيسية
            document.getElementById('startChallengeBtn').addEventListener('click', () => {
                switchScreen('stagesScreen');
            });

            document.getElementById('dailyChallengeBtn').addEventListener('click', () => {
                document.getElementById('dailyChallengeModal').classList.add('active');
                updateDailyChallenge();
            });

            // تحديث اسم اللاعب
            document.getElementById('playerName').addEventListener('click', () => {
                const newName = prompt('أدخل اسمك:', gameData.player.name);
                if (newName && newName.trim() !== '') {
                    gameData.player.name = newName.trim();
                    saveGameData();
                    updateHomeScreen();
                    showMessage(`تم تغيير الاسم إلى: ${gameData.player.name}`, true);
                }
            });

            // شاشة المراحل
            document.getElementById('backToHomeBtn').addEventListener('click', () => {
                switchScreen('homeScreen');
            });

            // شاشة اللعبة
            document.getElementById('pauseGameBtn').addEventListener('click', () => {
                clearInterval(gameData.currentGame.timerInterval);
                document.getElementById('settingsModal').classList.add('active');
            });

            document.getElementById('submitAnswerBtn').addEventListener('click', submitAnswer);

            // المساعدات
            document.getElementById('lifeline50').addEventListener('click', useFiftyFifty);
            document.getElementById('lifelineHint').addEventListener('click', useHint);
            document.getElementById('lifelineSkip').addEventListener('click', useSkip);
            document.getElementById('lifelineAudience').addEventListener('click', useAudience);

            // تبويبات الترتيب
            document.querySelectorAll('.ranking-tab').forEach(tab => {
                tab.addEventListener('click', () => {
                    document.querySelectorAll('.ranking-tab').forEach(t => t.classList.remove('active'));
                    tab.classList.add('active');
                    updateRankings(tab.getAttribute('data-tab'));
                });
            });

            // زر الصوت الأصغر
            document.getElementById('soundBtn').addEventListener('click', () => {
                gameData.player.settings.sound = !gameData.player.settings.sound;
                updateSoundButton();
                saveGameData();
            });

            // زر إغلاق شعار الترحيب
            document.getElementById('closeBanner').addEventListener('click', hideWelcomeBanner);

            // الإعدادات
            document.getElementById('saveSettingsBtn').addEventListener('click', () => {
                const newName = document.getElementById('playerNameInput').value.trim();
                if (newName) {
                    gameData.player.name = newName;
                }
                
                gameData.player.settings.difficulty = document.getElementById('difficultySelect').value;
                gameData.player.settings.questionsCount = document.getElementById('questionsCountSelect').value;
                gameData.player.settings.sound = document.getElementById('soundToggle').checked;
                
                saveGameData();
                updateHomeScreen();
                updateSoundButton();
                document.getElementById('settingsModal').classList.remove('active');
                
                showMessage("تم حفظ الإعدادات بنجاح!", true);
            });

            document.getElementById('closeSettingsBtn').addEventListener('click', () => {
                document.getElementById('settingsModal').classList.remove('active');
                if (gameData.currentGame.timerInterval === null && gameData.currentGame.questions.length > 0) {
                    startTimer();
                }
            });

            // نتائج اللعبة
            document.getElementById('backToStagesBtn').addEventListener('click', () => {
                document.getElementById('resultModal').classList.remove('active');
                switchScreen('stagesScreen');
            });

            document.getElementById('shareResultBtn').addEventListener('click', () => {
                const stageNumber = gameData.currentGame.currentStage + 1;
                const text = gameData.currentGame.gameLost ? 
                    `⚽ خسرت في المرحلة ${stageNumber} بعد ${gameData.currentGame.correctInGame} إجابة صحيحة في #تحدي_الكرة_الذهبية!` :
                    `🏆 حصلت على ${gameData.currentGame.score} نقطة في المرحلة ${stageNumber} (${gameData.currentGame.correctInGame}/${gameData.currentGame.totalQuestions}) في #تحدي_الكرة_الذهبية!`;
                
                if (navigator.share) {
                    navigator.share({
                        title: gameData.currentGame.gameLost ? 'نتيجتي في تحدّي الكرة الذهبية' : 'نتيجتي في تحدّي الكرة الذهبية',
                        text: text,
                        url: window.location.href
                    });
                } else {
                    navigator.clipboard.writeText(text).then(() => {
                        showMessage("تم نسخ النتيجة إلى الحافظة!", true);
                    });
                }
            });

            // شاشة المصمم
            document.getElementById('backFromDesignerBtn').addEventListener('click', () => {
                switchScreen('homeScreen');
            });

            document.getElementById('shareGameBtn').addEventListener('click', () => {
                const text = `⚽ انضم إلى #تحدي_الكرة_الذهبية!\n\nاختبر معرفتك بـ150+ سؤال حقيقي في كرة القدم مقسمة على 15 مرحلة.`;
                
                if (navigator.share) {
                    navigator.share({
                        title: 'تحدي الكرة الذهبية - اختبار معرفتك بكرة القدم',
                        text: text,
                        url: window.location.href
                    });
                } else {
                    navigator.clipboard.writeText(text).then(() => {
                        showMessage("تم نسخ رابط اللعبة إلى الحافظة!", true);
                    });
                }
            });

            // التحدي اليومي
            document.getElementById('closeDailyBtn').addEventListener('click', () => {
                document.getElementById('dailyChallengeModal').classList.remove('active');
            });

            document.getElementById('startDailyBtn').addEventListener('click', () => {
                document.getElementById('dailyChallengeModal').classList.remove('active');
                startDailyChallenge();
            });

            // إظهار شعار الترحيب عند النقر على العنوان
            document.querySelector('.app-title').addEventListener('click', () => {
                showWelcomeBanner();
            });

            // دعم لوحة المفاتيح
            document.addEventListener('keydown', (e) => {
                if (e.key >= '1' && e.key <= '4') {
                    const index = parseInt(e.key) - 1;
                    const currentScreen = document.querySelector('.game-screen.active').id;
                    if (currentScreen === 'gameScreen') {
                        selectAnswer(index);
                    }
                }
                else if (e.key === 'Enter') {
                    const currentScreen = document.querySelector('.game-screen.active').id;
                    if (currentScreen === 'gameScreen') {
                        document.getElementById('submitAnswerBtn').click();
                    }
                }
                else if (e.key === ' ') {
                    e.preventDefault();
                    document.getElementById('soundBtn').click();
                }
            });
        }

        function startDailyChallenge() {
            // يمكن إضافة منطق التحدي اليومي هنا
            showMessage("سيتم إضافة التحدي اليومي قريباً!", true);
        }

        // ==============================
        // بدء اللعبة
        // ==============================
        window.addEventListener('DOMContentLoaded', initGame);

        // إضافة CSS للرسوم المتحركة
        const style = document.createElement('style');
        style.textContent = `
            @keyframes fadeInOut {
                0%, 100% { opacity: 0; transform: translate(-50%, -50%) scale(0.8); }
                50% { opacity: 1; transform: translate(-50%, -50%) scale(1.1); }
            }
        `;
        document.head.appendChild(style);
    </script>
</body>
</html>

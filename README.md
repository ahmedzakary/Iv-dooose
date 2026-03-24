<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>OncoSim | Chemotherapy Preparation Simulator</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/gsap/3.11.4/gsap.min.js"></script>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/gsap/3.11.4/ScrollTrigger.min.js"></script>
    <script src="https://cdn.jsdelivr.net/npm/hls.js@latest"></script>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            -webkit-tap-highlight-color: transparent;
            -webkit-touch-callout: none;
            user-select: none;
            touch-action: manipulation;
        }

        :root {
            --primary: #1a73e8;
            --secondary: #0d47a1;
            --success: #00c853;
            --warning: #ffab00;
            --danger: #ff1744;
            --dark: #121212;
            --darker: #0a0a0a;
            --light: #f8f9fa;
            --gray: #5f6368;
            --sterile-blue: #e3f2fd;
            --contamination-red: #ffebee;
            --shadow-sm: 0 2px 8px rgba(0,0,0,0.15);
            --shadow-md: 0 4px 20px rgba(0,0,0,0.25);
            --shadow-lg: 0 8px 40px rgba(0,0,0,0.35);
            --transition: all 0.35s cubic-bezier(0.165, 0.84, 0.44, 1);
            --border-radius: 16px;
            --border-radius-lg: 24px;
            --border-radius-xl: 32px;
            --glass-bg: rgba(255, 255, 255, 0.08);
            --glass-border: rgba(255, 255, 255, 0.12);
        }

        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background: linear-gradient(135deg, var(--darker), #0f1c33);
            color: var(--light);
            overflow: hidden;
            height: 100vh;
            width: 100vw;
            position: relative;
            touch-action: none;
        }

        body::before {
            content: "";
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: 
                radial-gradient(circle at 10% 20%, rgba(26, 115, 232, 0.15) 0%, transparent 25%),
                radial-gradient(circle at 90% 80%, rgba(13, 71, 161, 0.1) 0%, transparent 30%),
                radial-gradient(circle at 50% 50%, rgba(0, 105, 217, 0.05) 0%, transparent 45%);
            z-index: -2;
        }

        .simulation-container {
            position: relative;
            width: 100%;
            height: 100vh;
            display: flex;
            flex-direction: column;
            overflow: hidden;
            perspective: 1500px;
        }

        /* Header Styles */
        .sim-header {
            position: relative;
            z-index: 100;
            padding: 16px 24px;
            display: flex;
            justify-content: space-between;
            align-items: center;
            background: rgba(18, 18, 18, 0.85);
            backdrop-filter: blur(12px);
            border-bottom: 1px solid var(--glass-border);
            height: 72px;
        }

        .logo {
            display: flex;
            align-items: center;
            gap: 12px;
            font-weight: 800;
            font-size: 1.5rem;
            background: linear-gradient(45deg, var(--primary), #0d47a1, #01579b);
            -webkit-background-clip: text;
            background-clip: text;
            color: transparent;
            letter-spacing: -0.5px;
        }

        .logo i {
            font-size: 2rem;
        }

        .user-profile {
            display: flex;
            align-items: center;
            gap: 12px;
            background: var(--glass-bg);
            border: 1px solid var(--glass-border);
            border-radius: 50px;
            padding: 8px 16px;
            backdrop-filter: blur(10px);
        }

        .xp-bar-container {
            position: absolute;
            bottom: 0;
            left: 0;
            width: 100%;
            height: 6px;
            background: rgba(255, 255, 255, 0.1);
        }

        .xp-bar {
            height: 100%;
            background: linear-gradient(90deg, var(--primary), #0d47a1);
            border-radius: 3px;
            width: 65%;
            transition: var(--transition);
        }

        /* Main Simulation Area */
        .sim-main {
            flex: 1;
            display: flex;
            position: relative;
            overflow: hidden;
            background: linear-gradient(to bottom, #0a1122 0%, #0d1a33 100%);
        }

        .environment {
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            z-index: 1;
        }

        .laminar-flow {
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            display: flex;
            justify-content: center;
            align-items: center;
            z-index: 5;
        }

        .hood-base {
            width: 90%;
            height: 85%;
            background: linear-gradient(145deg, #1a233a, #0f172a);
            border-radius: var(--border-radius-xl);
            box-shadow: var(--shadow-lg);
            position: relative;
            overflow: hidden;
            border: 2px solid var(--glass-border);
        }

        .hood-window {
            position: absolute;
            top: 8%;
            left: 5%;
            width: 90%;
            height: 84%;
            background: rgba(30, 41, 59, 0.92);
            border-radius: var(--border-radius-lg);
            border: 3px solid #4a6fa5;
            box-shadow: 
                inset 0 0 30px rgba(74, 111, 165, 0.3),
                0 0 20px rgba(26, 115, 232, 0.25);
            overflow: hidden;
        }

        .hood-interior {
            position: absolute;
            top: 12%;
            left: 8%;
            width: 84%;
            height: 78%;
            background: linear-gradient(145deg, #1e293b, #0f172a);
            border-radius: var(--border-radius-lg);
            border: 1px solid var(--glass-border);
            padding: 20px;
            display: flex;
            flex-direction: column;
            justify-content: space-between;
            overflow: hidden;
        }

        .airflow-visualization {
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            pointer-events: none;
            z-index: 10;
        }

        .particle {
            position: absolute;
            background: rgba(255, 255, 255, 0.6);
            border-radius: 50%;
            pointer-events: none;
            opacity: 0.7;
        }

        /* Equipment and Tools */
        .equipment-zone {
            position: absolute;
            bottom: 5%;
            left: 50%;
            transform: translateX(-50%);
            display: flex;
            gap: 24px;
            z-index: 30;
            width: 90%;
            justify-content: center;
        }

        .equipment-item {
            background: var(--glass-bg);
            border: 1px solid var(--glass-border);
            border-radius: var(--border-radius-lg);
            width: 140px;
            height: 140px;
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            gap: 8px;
            padding: 12px;
            box-shadow: var(--shadow-md);
            backdrop-filter: blur(10px);
            cursor: grab;
            transition: var(--transition);
            position: relative;
            overflow: hidden;
            touch-action: none;
        }

        .equipment-item:active {
            cursor: grabbing;
        }

        .equipment-item.selected {
            transform: scale(1.05);
            box-shadow: 0 0 0 3px var(--primary), var(--shadow-lg);
            z-index: 40;
        }

        .equipment-item.wrong {
            animation: pulseError 0.5s ease-in-out;
            box-shadow: 0 0 0 3px var(--danger), var(--shadow-lg);
        }

        .equipment-icon {
            font-size: 2.5rem;
            margin-bottom: 8px;
        }

        .syringe-tool {
            background: linear-gradient(135deg, #e3f2fd, #bbdefb);
            color: var(--secondary);
        }

        .vial-tool {
            background: linear-gradient(135deg, #e8f5e9, #c8e6c9);
            color: #1b5e20;
        }

        .iv-bag-tool {
            background: linear-gradient(135deg, #fff8e1, #ffecb3);
            color: #5d4037;
        }

        .gloves-tool {
            background: linear-gradient(135deg, #f3e5f5, #e1bee7);
            color: #4a148c;
        }

        .label-tool {
            background: linear-gradient(135deg, #e0f7fa, #b2ebf2);
            color: #006064;
        }

        /* Interactive Elements */
        .vial {
            position: absolute;
            width: 100px;
            height: 180px;
            background: linear-gradient(145deg, #e0e0e0, #ffffff);
            border-radius: 12px 12px 40px 40px;
            bottom: 15%;
            left: 25%;
            z-index: 25;
            display: flex;
            flex-direction: column;
            align-items: center;
            box-shadow: var(--shadow-md);
            transform-origin: center bottom;
            touch-action: none;
        }

        .vial-top {
            width: 60%;
            height: 25px;
            background: #2e7d32;
            border-radius: 8px 8px 0 0;
            margin-top: -2px;
            position: relative;
            z-index: 2;
        }

        .vial-stop {
            width: 70%;
            height: 15px;
            background: #9e9e9e;
            border-radius: 4px;
            margin-top: -5px;
            z-index: 1;
        }

        .vial-liquid {
            width: 85%;
            height: 60%;
            background: linear-gradient(to bottom, #4fc3f7, #0288d1);
            border-radius: 8px;
            margin-top: 15px;
            position: relative;
            overflow: hidden;
        }

        .vial-label {
            position: absolute;
            bottom: 25%;
            width: 70%;
            background: white;
            color: #0d47a1;
            font-weight: bold;
            text-align: center;
            padding: 4px 0;
            border-radius: 4px;
            font-size: 0.85rem;
            box-shadow: 0 2px 4px rgba(0,0,0,0.1);
        }

        .syringe {
            position: absolute;
            width: 60px;
            height: 200px;
            background: white;
            border-radius: 30px;
            bottom: 10%;
            right: 25%;
            z-index: 20;
            display: flex;
            flex-direction: column;
            align-items: center;
            box-shadow: var(--shadow-md);
            touch-action: none;
            transform-origin: center bottom;
        }

        .syringe-barrel {
            width: 90%;
            height: 80%;
            background: rgba(255, 255, 255, 0.95);
            border: 2px solid #e0e0e0;
            border-radius: 20px;
            margin-top: 15px;
            position: relative;
            overflow: hidden;
        }

        .syringe-liquid {
            position: absolute;
            bottom: 0;
            left: 0;
            width: 100%;
            height: 0%;
            background: linear-gradient(to top, #4fc3f7, #0288d1);
            border-radius: 0 0 16px 16px;
            transition: height 0.5s ease-out;
        }

        .syringe-plunger {
            width: 70%;
            height: 25%;
            background: #f5f5f5;
            border-radius: 15px 15px 0 0;
            border: 2px solid #e0e0e0;
            position: absolute;
            top: 0;
            left: 15%;
            cursor: grab;
        }

        .syringe-plunger:active {
            cursor: grabbing;
        }

        .syringe-tip {
            width: 40%;
            height: 25px;
            background: #616161;
            border-radius: 0 0 10px 10px;
            margin-top: -2px;
            position: relative;
        }

        .syringe-needle {
            position: absolute;
            bottom: -40px;
            left: 50%;
            transform: translateX(-50%);
            width: 4px;
            height: 40px;
            background: linear-gradient(to bottom, #9e9e9e, #616161);
            border-radius: 2px;
            display: none;
        }

        .syringe.selected .syringe-needle {
            display: block;
        }

        .iv-bag {
            position: absolute;
            width: 140px;
            height: 240px;
            background: rgba(255, 255, 255, 0.15);
            border: 3px solid #bbdefb;
            border-radius: 20px 20px 0 0;
            top: 15%;
            right: 15%;
            z-index: 15;
            display: flex;
            flex-direction: column;
            align-items: center;
            box-shadow: var(--shadow-md);
            touch-action: none;
        }

        .iv-bag-top {
            width: 40%;
            height: 30px;
            background: #90a4ae;
            border-radius: 15px 15px 0 0;
            margin-top: -3px;
        }

        .iv-bag-hanger {
            width: 60%;
            height: 20px;
            background: #546e7a;
            border-radius: 10px;
            margin-top: -10px;
            position: relative;
        }

        .iv-bag-hanger::before {
            content: "";
            position: absolute;
            top: -8px;
            left: 50%;
            transform: translateX(-50%);
            width: 24px;
            height: 16px;
            background: #37474f;
            border-radius: 8px 8px 0 0;
        }

        .iv-bag-liquid {
            width: 85%;
            height: 75%;
            background: rgba(255, 255, 255, 0.1);
            border-radius: 12px;
            margin-top: 10px;
            position: relative;
            overflow: hidden;
        }

        .iv-bag-liquid-fill {
            position: absolute;
            bottom: 0;
            left: 0;
            width: 100%;
            height: 15%;
            background: linear-gradient(to top, rgba(79, 195, 247, 0.7), rgba(2, 136, 209, 0.4));
            border-radius: 0 0 10px 10px;
            transition: height 0.8s ease-out;
        }

        .iv-bag-tube {
            width: 12px;
            height: 60px;
            background: #546e7a;
            border-radius: 0 0 6px 6px;
            margin-top: -5px;
            position: relative;
        }

        .iv-bag-tube::after {
            content: "";
            position: absolute;
            bottom: -15px;
            left: 50%;
            transform: translateX(-50%);
            width: 20px;
            height: 15px;
            background: #37474f;
            border-radius: 0 0 8px 8px;
        }

        /* Feedback System */
        .feedback-container {
            position: absolute;
            top: 50%;
            left: 50%;
            transform: translate(-50%, -50%) scale(0.8);
            opacity: 0;
            z-index: 100;
            background: white;
            color: var(--dark);
            padding: 20px 40px;
            border-radius: var(--border-radius-lg);
            font-weight: bold;
            font-size: 1.5rem;
            box-shadow: var(--shadow-lg);
            transition: all 0.4s cubic-bezier(0.175, 0.885, 0.32, 1.275);
        }

        .feedback-container.success {
            background: var(--success);
            color: white;
            transform: translate(-50%, -50%) scale(1);
            opacity: 1;
        }

        .feedback-container.error {
            background: var(--danger);
            color: white;
            transform: translate(-50%, -50%) scale(1);
            opacity: 1;
            animation: shake 0.5s;
        }

        .contamination-warning {
            position: absolute;
            top: 20%;
            left: 50%;
            transform: translateX(-50%) scale(0.9);
            opacity: 0;
            background: var(--danger);
            color: white;
            padding: 12px 30px;
            border-radius: 50px;
            font-weight: bold;
            z-index: 90;
            box-shadow: var(--shadow-md);
            transition: all 0.4s ease;
        }

        .contamination-warning.show {
            transform: translateX(-50%) scale(1);
            opacity: 1;
        }

        .glove-contamination {
            position: absolute;
            width: 120px;
            height: 150px;
            background: linear-gradient(135deg, #ffcdd2, #ef9a9a);
            border-radius: 16px;
            bottom: 15%;
            left: 15%;
            z-index: 22;
            display: none;
            animation: pulseContamination 2s infinite;
            box-shadow: 0 0 15px rgba(255, 23, 68, 0.5);
        }

        .glove-contamination.show {
            display: block;
        }

        /* Step Progress */
        .step-progress {
            position: absolute;
            bottom: 20px;
            left: 50%;
            transform: translateX(-50%);
            display: flex;
            gap: 12px;
            z-index: 50;
        }

        .step-indicator {
            width: 16px;
            height: 16px;
            border-radius: 50%;
            background: rgba(255, 255, 255, 0.3);
            transition: var(--transition);
        }

        .step-indicator.active {
            background: var(--primary);
            transform: scale(1.3);
        }

        .step-indicator.completed {
            background: var(--success);
        }

        /* Tutorial Overlay */
        .tutorial-overlay {
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: rgba(0, 0, 0, 0.85);
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            z-index: 200;
            padding: 20px;
            text-align: center;
            transition: opacity 0.5s ease;
        }

        .tutorial-title {
            font-size: 2.5rem;
            margin-bottom: 24px;
            background: linear-gradient(45deg, var(--primary), #0d47a1);
            -webkit-background-clip: text;
            background-clip: text;
            color: transparent;
            font-weight: 800;
        }

        .tutorial-description {
            font-size: 1.4rem;
            max-width: 700px;
            line-height: 1.5;
            margin-bottom: 40px;
            color: rgba(255, 255, 255, 0.85);
        }

        .start-button {
            background: linear-gradient(45deg, var(--primary), #0d47a1);
            color: white;
            border: none;
            padding: 18px 60px;
            font-size: 1.5rem;
            border-radius: 50px;
            font-weight: bold;
            cursor: pointer;
            transition: var(--transition);
            box-shadow: var(--shadow-lg);
            display: flex;
            align-items: center;
            gap: 12px;
        }

        .start-button:hover {
            transform: translateY(-2px);
            box-shadow: 0 10px 30px rgba(13, 71, 161, 0.4);
        }

        .start-button:active {
            transform: translateY(1px);
        }

        /* Animations */
        @keyframes pulseError {
            0% { box-shadow: 0 0 0 0 rgba(255, 23, 68, 0.4); }
            70% { box-shadow: 0 0 0 12px rgba(255, 23, 68,# Iv-dooose

# Physiology-quiz
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=yes">
    <title>Physiology Quiz | Circulation & Heart - Complete Bank</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Inter', system-ui, -apple-system, 'Segoe UI', Roboto, Helvetica, sans-serif;
        }

        body {
            background: linear-gradient(135deg, #eef2f9 0%, #dce5f0 100%);
            min-height: 100vh;
            padding: 1.5rem 1rem;
        }

        .app-container {
            max-width: 1000px;
            margin: 0 auto;
        }

        .card-panel {
            background: rgba(255,255,255,0.98);
            border-radius: 2rem;
            box-shadow: 0 25px 45px -12px rgba(0,0,0,0.25);
            overflow: hidden;
        }

        .screen {
            display: none;
            animation: fadeSlide 0.35s ease-out;
        }

        .screen.active {
            display: block;
        }

        @keyframes fadeSlide {
            from { opacity: 0; transform: translateY(12px); }
            to { opacity: 1; transform: translateY(0); }
        }

        .hero {
            text-align: center;
            padding: 1.8rem 1rem 1rem;
            background: #ffffffcc;
        }
        .hero h1 {
            font-size: 2rem;
            background: linear-gradient(120deg, #1a3c6e, #2b4c8c);
            -webkit-background-clip: text;
            background-clip: text;
            color: transparent;
        }
        .hero p {
            color: #2c3e66;
            font-weight: 500;
        }

        .quiz-header {
            padding: 1rem 1.8rem;
            background: #f8fafd;
            border-bottom: 1px solid #e2edf2;
            display: flex;
            justify-content: space-between;
            align-items: center;
            flex-wrap: wrap;
            gap: 0.8rem;
        }
        .stats {
            display: flex;
            gap: 1.2rem;
            font-weight: 600;
            color: #1e3a5f;
        }
        .progress-container {
            flex: 1;
            max-width: 260px;
            height: 8px;
            background: #e0e7f0;
            border-radius: 12px;
            overflow: hidden;
        }
        .progress-fill {
            width: 0%;
            height: 100%;
            background: linear-gradient(90deg, #2a6f8f, #3b8db0);
            transition: width 0.25s ease;
        }

        .quiz-body {
            padding: 1.8rem;
        }
        #question-text {
            font-size: 1.5rem;
            font-weight: 600;
            color: #0c2b46;
            margin-bottom: 1.5rem;
            line-height: 1.3;
        }

        .options-area {
            display: flex;
            flex-direction: column;
            gap: 0.9rem;
            margin-bottom: 1.5rem;
        }
        .opt-card {
            background: #fbfdff;
            border: 1.5px solid #e2ecf7;
            border-radius: 1.2rem;
            padding: 1rem 1.2rem;
            font-weight: 500;
            cursor: pointer;
            transition: all 0.12s;
            color: #1f3a5f;
        }
        .opt-card:hover {
            background: #eef3fc;
            border-color: #8aadcc;
        }
        .opt-card.selected {
            background: #d9ecfe;
            border-color: #2a6f8f;
            color: #0a2b44;
            font-weight: 600;
        }
        .opt-card.disabled-opt {
            pointer-events: none;
            opacity: 0.7;
        }

        .feedback-message {
            margin: 1rem 0 1.2rem;
            padding: 0.9rem 1rem;
            border-radius: 1.2rem;
            background: #f1f9fe;
            border-left: 6px solid #2a9d8f;
            font-size: 0.95rem;
        }

        .quiz-actions {
            display: flex;
            justify-content: space-between;
            gap: 1rem;
            margin-top: 0.5rem;
            flex-wrap: wrap;
        }
        .btn {
            border: none;
            padding: 0.75rem 1.4rem;
            border-radius: 2.5rem;
            font-weight: 600;
            cursor: pointer;
            transition: 0.15s;
            font-size: 0.9rem;
        }
        .btn-primary {
            background: #1f6392;
            color: white;
            box-shadow: 0 2px 6px rgba(0,0,0,0.1);
        }
        .btn-primary:hover {
            background: #0e4a70;
            transform: scale(0.97);
        }
        .btn-outline {
            background: transparent;
            border: 1.5px solid #8aa5c2;
            color: #1f4970;
        }
        .btn-outline:hover {
            background: #e4edf8;
        }
        .btn-success {
            background: #2b7a4b;
            color: white;
        }
        .btn:disabled {
            opacity: 0.5;
            cursor: not-allowed;
        }

        .results-card {
            padding: 1.5rem;
            text-align: center;
        }
        .score-circle {
            width: 130px;
            height: 130px;
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            margin: 1rem auto;
        }
        .inner-score {
            background: white;
            width: 100px;
            height: 100px;
            border-radius: 50%;
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            font-size: 2rem;
            font-weight: bold;
        }
        .topic-badge {
            background: #e9eff7;
            display: inline-block;
            padding: 0.3rem 1rem;
            border-radius: 30px;
            font-size: 0.8rem;
            font-weight: 600;
        }

        @media (max-width: 550px) {
            .quiz-body { padding: 1.2rem; }
            #question-text { font-size: 1.2rem; }
            .btn { padding: 0.6rem 1rem; }
        }
    </style>
</head>
<body>
<div class="app-container">
    <div id="start-screen" class="screen active">
        <div class="card-panel">
            <div class="hero">
                <h1>❤️ Circulation & Heart Physiology</h1>
                <p>Complete Question Bank | 85+ Questions from Original Document</p>
                <p style="font-size: 0.85rem; margin-top: 0.5rem;">🔄 Questions are SHUFFLED every time you start</p>
            </div>
            <div style="padding: 2rem; text-align: center;">
                <button class="btn btn-primary" id="startQuizBtn" style="padding: 1rem 2.5rem; font-size: 1.2rem;">📚 Start Quiz</button>
                <p style="margin-top: 1.5rem; color: #4f6f8f;">📊 Topics: Cardiac Innervation | Hemodynamics | Vascular Physiology | Microcirculation | Blood Pressure Regulation</p>
            </div>
        </div>
    </div>

    <div id="quiz-screen" class="screen">
        <div class="card-panel">
            <div class="quiz-header">
                <div class="stats">
                    <span>❤️ Circulation Physiology</span>
                    <span>📋 Q<span id="q-num">1</span>/<span id="q-total">0</span></span>
                    <span>🏆 Score: <span id="live-score">0</span></span>
                </div>
                <div class="progress-container">
                    <div class="progress-fill" id="quiz-progress-fill"></div>
                </div>
            </div>
            <div class="quiz-body">
                <div id="question-text">Loading...</div>
                <div class="options-area" id="options-list"></div>
                <div id="feedback-area" class="feedback-message" style="display: none;"></div>
                <div class="quiz-actions">
                    <button class="btn btn-outline" id="prevQuestionBtn" disabled>◀ Previous</button>
                    <button class="btn btn-primary" id="confirmAnswerBtn">✅ Confirm Answer</button>
                    <button class="btn btn-outline" id="nextQuestionBtn" disabled>Next ▶</button>
                    <button class="btn btn-success" id="finishQuizBtn" style="display: none;">🏁 Finish Quiz</button>
                </div>
                <div style="margin-top: 1rem; text-align: center;">
                    <button class="btn btn-outline" id="backToStartBtn" style="background:#f0f2f5;">📂 Back to Start</button>
                </div>
            </div>
        </div>
    </div>

    <div id="results-screen" class="screen">
        <div class="card-panel">
            <div class="results-card">
                <h2>📊 Quiz Results</h2>
                <div class="score-circle" id="result-circle">
                    <div class="inner-score"><span id="result-percent">0</span>%</div>
                </div>
                <p style="font-size: 1.5rem; font-weight: 700;" id="result-score-text">0/0</p>
                <p id="result-feedback-msg" style="margin: 0.8rem 0;"></p>
                <div style="margin-top: 1.5rem; display: flex; gap: 1rem; justify-content: center; flex-wrap: wrap;">
                    <button class="btn btn-primary" id="retakeQuizBtn">🔄 Retake Quiz (Shuffled)</button>
                    <button class="btn btn-outline" id="newQuizBtn">📖 Back to Start</button>
                </div>
            </div>
        </div>
    </div>
</div>

<script>
    // ==============================================================
    // COMPLETE CIRCULATION PHYSIOLOGY BANK
    // Extracted from "6.Physiology of the circulation.pdf"
    // All 85+ questions with correct answers preserved
    // ==============================================================
    const circulationBank = [
        { text: "By increasing the concentration of potassium ions in the blood occurs:", options: ["reducing heart rate", "increase in excitation rate", "bundle branch block", "increased heart rate", "increased myocardial contractility"], correct: 0 },
        { text: "The centers of sympathetic innervation of the heart are located in:", options: ["upper cervical segments", "upper thoracic segments", "medulla", "thalamus", "lateral horns of thoraco-lumbar spinal cord"], correct: 1 },
        { text: "In the endings of the fibers of the vagus, innervating the heart, is allocated:", options: ["adrenaline", "serotonin", "acetylcholine", "GABA", "glycine"], correct: 2 },
        { text: "The vagus nerve affects the heart:", options: ["negative chrono-, ino-, batmo- and dromotropic", "negative chrono/ino/batmo, positive dromotropic", "negative chrono/inotropic, positive batmo/dromotropic", "positive all effects", "positive ino/batmo, negative chrono/dromotropic"], correct: 0 },
        { text: "Vagus nerve acts on the target cells of the heart through:", options: ["alpha-adrenergic", "beta-adrenergic", "N-cholinergic", "M-cholinergic", "GABA receptors"], correct: 3 },
        { text: "Mechanism of negative chronotropic vagus effect:", options: ["decreased rate of slow diastolic depolarization", "increased slow diastolic depolarization", "wave-like change", "gradual increase", "amplification of ion currents"], correct: 0 },
        { text: "To block inhibitory parasympathetic effects on the heart, use:", options: ["M-cholinergic blocker", "N-cholinergic blocker", "beta-blocker", "alpha-blocker", "histamine blocker"], correct: 0 },
        { text: "Sympathetic nerve endings secrete:", options: ["acetylcholine", "adrenaline", "noradrenaline", "GABA", "glycine"], correct: 2 },
        { text: "Eliminate sympathetic influence using blocker of:", options: ["alpha-adrenergic", "beta-adrenergic (anaprilin)", "N-cholinergic", "M-cholinergic", "GABA"], correct: 1 },
        { text: "Sympathetic nerves cause in the heart:", options: ["negative chrono/ino/batmo/dromotropic", "negative chrono/ino/batmo & positive dromotropic", "negative chrono/inotropic, positive batmo/dromotropic", "positive chrono-, ino-, batmo- and dromotropic", "positive ino/batmo, negative chrono/dromotropic"], correct: 3 },
        { text: "Mechanism of positive chronotropic influence of sympathetic nerves:", options: ["increasing rate of slow diastolic depolarization", "decreasing rate", "wave-like change", "gradual decrease", "weakening ion currents"], correct: 0 },
        { text: "Sympathetic influence on heart via interaction with:", options: ["H1-receptors", "beta-adrenoreceptors", "M-cholinergic", "S-receptors", "H2-receptors"], correct: 1 },
        { text: "Vagus nerve effect realized via interaction with:", options: ["alpha1-adrenergic", "beta-adrenergic", "N-cholinergic", "M-cholinergic", "alpha2-adrenergic"], correct: 3 },
        { text: "When calcium chloride is added to isolated heart:", options: ["cardiac arrest in systole", "cardiac arrest in diastole", "heart rate reduction", "reduced contractility", "reduced myocardial tone"], correct: 0 },
        { text: "Goltz reflex receptive zone located in:", options: ["mouth of hollow veins", "sclera", "peritoneum", "kidneys", "carotid sinus"], correct: 2 },
        { text: "Danini-Aschner reflex receptive zone located in:", options: ["mouth of hollow veins", "sclera", "peritoneum", "kidneys", "carotid sinus"], correct: 1 },
        { text: "With increasing venous return, systolic volume:", options: ["increases (Frank-Starling)", "decreases (vagal)", "increases (Anrep)", "decreases (Bowditch)", "no change"], correct: 0 },
        { text: "Main factors increasing heart rate during exercise:", options: ["decreased sympathetic tone", "increased sympathetic tone", "decreased parasympathetic tone", "increased parasympathetic tone", "hypothalamic influence"], correct: 1 },
        { text: "Adrenaline effect on heart:", options: ["positive chrono/ino/batmo/dromotropic", "negative all", "negative chrono/ino/batmo, positive dromotropic", "negative chrono/inotropic, positive batmo/dromotropic", "positive ino/batmo, negative chrono/dromotropic"], correct: 0 },
        { text: "Minute volume = ?", options: ["HR × stroke volume", "BP × blood volume", "HR × blood volume", "BP × HR", "HR × end-systolic volume"], correct: 0 },
        { text: "Heart rate after sympathetic nerve cutting:", options: ["decrease", "increase", "stop", "hardly change", "first decrease then increase"], correct: 3 },
        { text: "Isolated heart contraction rate when cooled:", options: ["no change", "increase", "decrease", "increase then decrease", "slight increase then stop"], correct: 2 },
        { text: "With increased BP in aortic arch and carotid sinus, heart rate:", options: ["decreases", "no change", "increases", "increase then decrease", "stops"], correct: 0 },
        { text: "When struck on frog's abdomen, heart activity:", options: ["increases due to decreased vagal tone", "no change", "increases due to sympathetic excitation", "decreases due to increased vagal tone", "increases due to increased vagal tone"], correct: 3 },
        { text: "When temperature of saline increases, isolated heart rate:", options: ["no change", "decrease (slower metabolism)", "increase (faster metabolism)", "increase due to reduced automation", "decrease due to increased excitability"], correct: 2 },
        { text: "When irritating peripheral segment of sympathetic nerve, heart rate:", options: ["no change", "decrease", "increase", "stop", "stop then normal"], correct: 2 },
        { text: "After heart denervation, heart rate:", options: ["no change", "decrease", "increase", "stop", "irregular"], correct: 1 },
        { text: "Resistive vessels are called:", options: ["aorta and vena cava", "veins and venules", "arterio-venous anastomoses", "large elastic arteries", "arterioles and precapillaries"], correct: 4 },
        { text: "Main function of resistance vessels:", options: ["blood deposition", "exchange", "osmotic stabilization", "stabilize BP & redistribute blood flow", "stabilize venous pressure"], correct: 3 },
        { text: "Main metabolic link in microcirculation:", options: ["veins", "arterioles", "major arteries", "capillaries", "shunt vessels"], correct: 3 },
        { text: "Lowest linear velocity of blood flow is at:", options: ["arteries", "arterioles", "capillaries", "venules", "shunt vessels"], correct: 2 },
        { text: "Volumetric blood flow rate:", options: ["smallest in veins", "max at beginning", "only changes in capillaries", "same in all parts", "only changes in arterioles"], correct: 3 },
        { text: "Linear velocity of blood flow:", options: ["same in all parts", "changes along vascular bed", "only changes in capillaries", "only changes in arterioles", "depends on cardiac cycle"], correct: 1 },
        { text: "Normal diastolic pressure in brachial artery (mmHg):", options: ["90-110", "70-90", "40-60", "30-50", "120-130"], correct: 1 },
        { text: "Average BP is closer to:", options: ["systolic", "pulse pressure", "minute volume", "central pulse", "diastolic pressure"], correct: 4 },
        { text: "Veins play role as:", options: ["capacitive vessels", "resistive vessels", "blood depot", "compression chamber", "exchange vessels"], correct: 0 },
        { text: "Linear velocity in veins compared to arteries:", options: ["same as capillaries", "more than arteries", "less than arteries", "less than capillaries", "same as arteries"], correct: 2 },
        { text: "Lowest BP measured in brachial artery occurs:", options: ["during diastole", "during ejection", "during isometric relaxation", "during systole", "end of protodiastole"], correct: 0 },
        { text: "Greatest resistance to blood flow provided by:", options: ["aorta", "arterio-venous anastomoses", "capillaries", "veins", "arterioles"], correct: 4 },
        { text: "Vasodilation is usually result of:", options: ["reduced pressor zone activity", "sympathetic excitation", "norepinephrine in blood", "increased smooth muscle tone", "removal of metabolites"], correct: 0 },
        { text: "Rapid mechanism of BP regulation:", options: ["vasopressin", "aldosterone", "transcapillary fluid shift", "baroreceptor reflexes", "insulin"], correct: 3 },
        { text: "Slow mechanism of BP regulation includes:", options: ["baroreceptor reflexes", "insulin secretion", "change in deposited blood", "ADH/natriuretic hormones", "transcapillary transition"], correct: 3 },
        { text: "Vascular smooth muscle tone maintained by:", options: ["parasympathetic nerves", "sympathetic nerves", "cerebral cortex", "anterior horn neurons", "posterior horn neurons"], correct: 1 },
        { text: "Diastolic pressure mainly depends on:", options: ["kidney work", "interstitial fluid formation", "peripheral resistance & elasticity", "ventricular filling", "venous velocity"], correct: 2 },
        { text: "With decreased oncotic pressure, interstitial fluid formation:", options: ["increases", "decreases", "no change", "increases then decreases", "decreases then increases"], correct: 0 },
        { text: "Driving force for filtration at arterial end of capillary:", options: ["hydrostatic pressure of blood", "oncotic pressure of blood", "hydrostatic pressure of interstitial fluid", "osmotic pressure of blood", "negative hydrostatic pressure"], correct: 0 },
        { text: "Pulse wave propagation velocity depends on:", options: ["gender", "elasticity of vascular wall", "vessel length", "blood flow speed", "heart work"], correct: 1 },
        { text: "Anacrotic of sphygmogram matches:", options: ["beginning of ejection", "end of ejection", "voltage period", "end of protodiastole", "beginning of protodiastole"], correct: 0 },
        { text: "Capillaries play role as:", options: ["capacitive", "resistive", "compression chamber", "exchange vessels", "shock absorbent"], correct: 3 },
        { text: "Driving force for reabsorption at venous end of capillary:", options: ["hydrodynamic pressure", "oncotic pressure of tissue fluid", "osmotic pressure of tissue fluid", "positive hydrostatic pressure", "oncotic blood plasma pressure"], correct: 4 },
        { text: "Sympathetic effects via alpha-adrenergic receptors on vascular tone:", options: ["lower", "no change", "raise then lower", "raise", "lower then increase"], correct: 3 },
        { text: "Sympathetic effects via beta-adrenergic receptors on vascular tone:", options: ["raise", "lower", "no change", "raise then lower", "lower then increase"], correct: 1 },
        { text: "Correct statement about innervation:", options: ["all vessels have only sympathetic", "all vessels have parasympathetic", "all vessels have both", "all have sympathetic, some have parasympathetic", "all have parasympathetic, some have sympathetic"], correct: 3 },
        { text: "Vasomotor center located in:", options: ["spinal cord", "pons", "medulla oblongata", "hypothalamus", "cerebral cortex"], correct: 2 },
        { text: "Time of full blood circulation (sec):", options: ["90-120", "40-45", "20-23", "1200-1380", "1.5-2"], correct: 2 },
        { text: "Substance that directly increases vascular tone:", options: ["albumin", "renin", "adenosine", "insulin", "angiotensin II"], correct: 4 },
        { text: "Normal systolic pressure in brachial artery (adult rest):", options: ["100-109", "110-120", "40-50", "60-80", "90-100"], correct: 1 },
        { text: "Systolic pressure mainly depends on:", options: ["cardiac contractile force", "arteriolar lumen", "blood viscosity", "HR", "venous lumen"], correct: 0 },
        { text: "Sphygmogram amplitude indicates:", options: ["right ventricular force", "left ventricular force", "pulmonary pressure", "systemic BP", "pulse pressure"], correct: 1 },
        { text: "Normal diastolic pressure in brachial artery:", options: ["110-120", "40-50", "30-35", "60-80", "30-40"], correct: 3 },
        { text: "Reflex maintenance of depressor zone tone from:", options: ["carotid sinus & aortic arch baroreceptors", "skin thermoreceptors", "skin mechanoreceptors", "myocardial stretch receptors", "vena cava baroreceptors"], correct: 0 },
        { text: "Pressor zone receives afferent impulses from:", options: ["baroreceptors", "chemoreceptors", "thermoreceptors", "osmoreceptors", "nociceptors"], correct: 1 },
        { text: "Normal systolic pressure:", options: ["50-90", "80-100", "110-130", "150-160", "10-20"], correct: 2 },
        { text: "Functional parts of systemic circulation:", options: ["aorta, capillaries, veins", "small arteries, capillaries, venules, veins", "aorta, small arteries, capillaries", "aorta, small arteries, capillaries, venules, veins", "aorta, small arteries, venules, veins"], correct: 3 },
        { text: "Factors providing blood flow:", options: ["myocardial excitability", "blood viscosity", "osmotic pressure", "pressure difference & vascular resistance", "oncotic pressure"], correct: 3 },
        { text: "\"Amortization chamber\" vessels:", options: ["capillaries", "aorta and large arteries", "small arteries", "vena cava", "large veins"], correct: 1 },
        { text: "\"Exchange vessels\" are:", options: ["aorta", "large arteries", "small arteries", "capillaries", "large veins"], correct: 3 },
        { text: "Diastolic pressure value normal (mmHg):", options: ["90", "120", "80", "40", "180"], correct: 2 },
        { text: "Pulse curve is called:", options: ["MCG", "sphygmogram", "ECG", "BP curve", "protodiastole"], correct: 1 },
        { text: "Blood flow linear velocity in capillaries (mm/s):", options: ["0.5-1", "5-6 m/s", "0.15-0.2 m/s", "3-4 m/s", "20-30 m/s"], correct: 0 },
        { text: "Linear velocity in venae cavae (cm/s):", options: ["5-10 mm/s", "20-25", "2-4 m/s", "10-12 m/s", "2-4 cm/s"], correct: 1 },
        { text: "\"Capacitance vessels\" are:", options: ["aorta", "arteries", "arterioles", "capillaries", "venules and veins"], correct: 4 },
        { text: "Diastolic pressure is:", options: ["systolic-diastolic difference", "lowest arterial pressure", "systolic-average difference", "highest arterial pressure", "average pressure"], correct: 1 },
        { text: "Factors affecting peripheral resistance:", options: ["blood flow speed", "cardiac contractility", "pulse pressure", "blood viscosity & vessel diameter", "heart rate"], correct: 3 },
        { text: "Velocity of pulse wave in large arteries (m/s):", options: ["0.5-2", "2-4", "5-8", "25-30", "3-8 m/min"], correct: 2 },
        { text: "Sphygmogram of aorta includes:", options: ["atrial systole/diastole", "ventricular systole/diastole", "anacrotic and catacrotic", "rapid upstroke and plateau", "refractory periods"], correct: 2 },
        { text: "Pressure varies with cardiac cycle in:", options: ["aorta and large arteries", "small arteries", "arterioles", "capillaries", "venules"], correct: 0 },
        { text: "\"Blood reservoirs\" include:", options: ["aorta", "capillaries", "large abdominal veins and skin venous plexus", "small arteries", "venules"], correct: 2 },
        { text: "Method of Riva-Rocci measures:", options: ["pulse pressure", "diastolic", "systolic", "systolic+diastolic", "mean pressure"], correct: 2 },
        { text: "Method of Korotkov measures:", options: ["pulse pressure", "diastolic", "systolic", "systolic+diastolic", "mean pressure"], correct: 3 },
        { text: "BP on arterial end of capillary (mmHg):", options: ["10-15", "30-40", "50-60", "70-80", "100-120"], correct: 1 },
        { text: "BP on venous end of capillary (mmHg):", options: ["10-15", "30-40", "50-60", "70-80", "100-120"], correct: 0 },
        { text: "Effect of increased tissue metabolism on local blood flow:", options: ["decrease", "no change", "increase", "remains low", "remains increased"], correct: 2 },
        { text: "Most important vasoconstrictor factors:", options: ["bradykinin,histamine,prostaglandins", "noradrenaline,angiotensin,vasopressin,endothelin", "adenosine,CO2,lactate", "only CO2", "CO2 and H+"], correct: 1 },
        { text: "Most important vasodilator factors:", options: ["bradykinin,serotonin,histamine,prostaglandins", "noradrenaline,angiotensin", "adenosine,CO2,lactate", "only CO2", "CO2 and H+"], correct: 0 },
        { text: "Vasoconstrictor substance formed by kidneys:", options: ["serotonin", "bradykinin", "renin", "histamine", "CO2"], correct: 2 },
        { text: "Cardiovascular center location:", options: ["cerebral cortex", "pons", "medulla oblongata", "cerebellum", "hypothalamus"], correct: 2 },
        { text: "Adrenaline in high concentration interacts with:", options: ["alpha-adrenergic", "beta-adrenergic", "N-cholinergic", "M-cholinergic", "serotonin"], correct: 0 },
        { text: "Adrenaline in low concentration interacts with:", options: ["alpha-adrenergic", "beta-adrenergic", "N-cholinergic", "M-cholinergic", "serotonin"], correct: 1 },
        { text: "Alpha-adrenergic receptors predominate in:", options: ["brain and heart", "digestive tract", "liver", "skin", "genitals"], correct: 3 },
        { text: "Beta-adrenergic receptors predominate in:", options: ["brain and heart", "digestive tract", "liver", "skin", "genitals"], correct: 0 },
        { text: "Receptors sensing BP changes:", options: ["chemoreceptors", "baroreceptors", "N-cholinergic", "M-cholinergic", "serotonin"], correct: 1 },
        { text: "Receptors responding to blood chemical composition:", options: ["chemoreceptors", "baroreceptors", "N-cholinergic", "M-cholinergic", "serotonin"], correct: 0 },
        { text: "Irritation of chemoreceptors of aortic arch causes:", options: ["vasoconstriction, pressure increases", "vasodilation, pressure decreases", "constriction no change", "no diameter change", "dilation pressure increases"], correct: 0 },
        { text: "Irritation of baroreceptors of aortic arch causes:", options: ["vasoconstriction, pressure increases", "vasodilation, pressure decreases", "constriction no change", "no diameter change", "dilation pressure increases"], correct: 1 },
        { text: "Impulses from chemoreceptors activate:", options: ["both pressor & depressor", "only pressor", "only depressor", "depressor & inhibit pressor", "pressor & inhibit depressor"], correct: 4 },
        { text: "Lymph formed per day (ml):", options: ["500-800", "300-400", "1200-1600", "50-60", "3000-3500"], correct: 2 },
        { text: "With baroreceptor irritation, BP:", options: ["decreases", "increases", "no change", "pulse pressure increases", "mean pressure increases"], correct: 0 },
        { text: "Difference between systolic and diastolic is:", options: ["systolic", "diastolic", "pulse pressure", "mean pressure", "stroke volume"], correct: 2 },
        { text: "Minute volume of heart is:", options: ["HR × stroke volume", "stroke volume", "heart volume", "ventricular volume", "systolic volume"], correct: 0 },
        { text: "Most pronounced BP drop occurs in:", options: ["aorta", "arterioles", "capillaries", "venules", "veins"], correct: 1 },
        { text: "Greatest total resistance to blood flow:", options: ["aorta", "arterioles", "capillaries", "venules", "veins"], correct: 1 },
        { text: "Highest BP in cardiovascular system:", options: ["aorta", "arterioles", "capillaries", "venules", "veins"], correct: 0 },
        { text: "Greatest pressure during ventricular systole:", options: ["systolic", "diastolic", "sphygmic", "mean", "arterial"], correct: 0 },
        { text: "Norepinephrine interacts with:", options: ["beta-adrenergic", "V1", "V2", "alpha-adrenergic", "H1"], correct: 3 },
        { text: "Vasopressin interacts with:", options: ["beta2", "V1 receptors", "H2", "alpha1", "H1"], correct: 1 },
        { text: "Registration of arterial pulse method:", options: ["rheovasography", "rheoencephalography", "sphygmography", "phlebography", "ECG"], correct: 2 },
        { text: "Sympathetic effects cause severe vasoconstriction in:", options: ["coronary vessels", "lung vessels", "skin blood vessels", "striated muscle vessels", "aorta"], correct: 2 },
        { text: "On ECG, increased vagal tone causes:", options: ["wave amplitude reduction", "increased QRS duration", "P-Q interval prolongation", "increased P wave duration", "increased wave amplitude"], correct: 2 }
    ];

    // Shuffle function
    function shuffleArray(arr) {
        for (let i = arr.length - 1; i > 0; i--) {
            const j = Math.floor(Math.random() * (i + 1));
            [arr[i], arr[j]] = [arr[j], arr[i]];
        }
        return arr;
    }

    let activeQuestions = [];
    let userAnswers = [];
    let confirmedState = [];
    let currentQIndex = 0;
    let currentScore = 0;

    const startScreen = document.getElementById('start-screen');
    const quizScreen = document.getElementById('quiz-screen');
    const resultsScreen = document.getElementById('results-screen');
    const qNumSpan = document.getElementById('q-num');
    const qTotalSpan = document.getElementById('q-total');
    const liveScoreSpan = document.getElementById('live-score');
    const progressFillQuiz = document.getElementById('quiz-progress-fill');
    const questionTextDiv = document.getElementById('question-text');
    const optionsContainer = document.getElementById('options-list');
    const feedbackArea = document.getElementById('feedback-area');
    const prevBtn = document.getElementById('prevQuestionBtn');
    const nextBtn = document.getElementById('nextQuestionBtn');
    const confirmBtn = document.getElementById('confirmAnswerBtn');
    const finishBtn = document.getElementById('finishQuizBtn');
    const backToStartBtn = document.getElementById('backToStartBtn');
    const startQuizBtn = document.getElementById('startQuizBtn');
    const resultPercentSpan = document.getElementById('result-percent');
    const resultScoreText = document.getElementById('result-score-text');
    const resultFeedbackMsg = document.getElementById('result-feedback-msg');
    const retakeQuizBtn = document.getElementById('retakeQuizBtn');
    const newQuizBtn = document.getElementById('newQuizBtn');
    const resultCircle = document.getElementById('result-circle');

    function startQuiz() {
        activeQuestions = shuffleArray([...circulationBank]);
        userAnswers = new Array(activeQuestions.length).fill(null);
        confirmedState = new Array(activeQuestions.length).fill(false);
        currentQIndex = 0;
        currentScore = 0;
        qTotalSpan.innerText = activeQuestions.length;
        updateScoreAndProgress();
        renderCurrentQuestion();
        startScreen.classList.remove('active');
        quizScreen.classList.add('active');
        resultsScreen.classList.remove('active');
        prevBtn.disabled = true;
        nextBtn.disabled = true;
        confirmBtn.disabled = false;
        finishBtn.style.display = 'none';
    }

    function updateScoreAndProgress() {
        let computed = 0;
        for (let i = 0; i < activeQuestions.length; i++) {
            if (confirmedState[i] && userAnswers[i] === activeQuestions[i].correct) computed++;
        }
        currentScore = computed;
        liveScoreSpan.innerText = currentScore;
        const answeredCount = confirmedState.filter(v => v === true).length;
        progressFillQuiz.style.width = `${(answeredCount / activeQuestions.length) * 100}%`;
    }

    function renderCurrentQuestion() {
        if (!activeQuestions.length) return;
        const q = activeQuestions[currentQIndex];
        questionTextDiv.innerText = `${currentQIndex + 1}. ${q.text}`;
        optionsContainer.innerHTML = '';
        q.options.forEach((opt, idx) => {
            const div = document.createElement('div');
            div.className = 'opt-card';
            if (userAnswers[currentQIndex] === idx) div.classList.add('selected');
            if (confirmedState[currentQIndex]) div.classList.add('disabled-opt');
            div.innerHTML = `${String.fromCharCode(65 + idx)}. ${opt}`;
            if (!confirmedState[currentQIndex]) {
                div.onclick = () => {
                    userAnswers[currentQIndex] = idx;
                    renderCurrentQuestion();
                };
            }
            optionsContainer.appendChild(div);
        });
        
        if (confirmedState[currentQIndex]) {
            const isCorrect = (userAnswers[currentQIndex] === q.correct);
            feedbackArea.style.display = 'block';
            feedbackArea.innerHTML = isCorrect ? `✅ Correct: ${q.options[q.correct]}` : `❌ Incorrect. Correct: ${q.options[q.correct]}`;
            feedbackArea.style.background = isCorrect ? "#e0f7e8" : "#ffe6e5";
        } else {
            feedbackArea.style.display = 'none';
        }
        
        prevBtn.disabled = (currentQIndex === 0);
        
        if (currentQIndex === activeQuestions.length - 1) {
            nextBtn.disabled = true;
            finishBtn.style.display = 'inline-block';
        } else {
            nextBtn.disabled = !confirmedState[currentQIndex];
            finishBtn.style.display = 'none';
        }
        
        qNumSpan.innerText = currentQIndex + 1;
    }

    function confirmCurrentAnswer() {
        if (confirmedState[currentQIndex]) {
            feedbackArea.style.display = 'block';
            feedbackArea.innerHTML = `⚠️ Already confirmed`;
            return;
        }
        if (userAnswers[currentQIndex] === null) {
            feedbackArea.style.display = 'block';
            feedbackArea.innerHTML = `❗ Select an answer first`;
            return;
        }
        confirmedState[currentQIndex] = true;
        updateScoreAndProgress();
        renderCurrentQuestion();
        if (currentQIndex !== activeQuestions.length - 1) {
            nextBtn.disabled = false;
        } else {
            finishBtn.style.display = 'inline-block';
        }
    }

    function nextQuestion() {
        if (!confirmedState[currentQIndex]) {
            feedbackArea.style.display = 'block';
            feedbackArea.innerHTML = `⚠️ Confirm answer first`;
            return;
        }
        if (currentQIndex + 1 < activeQuestions.length) {
            currentQIndex++;
            renderCurrentQuestion();
        }
    }

    function prevQuestion() {
        if (currentQIndex > 0) {
            currentQIndex--;
            renderCurrentQuestion();
        }
    }

    function finishQuiz() {
        if (!confirmedState[currentQIndex]) {
            feedbackArea.style.display = 'block';
            feedbackArea.innerHTML = `❗ Confirm last answer`;
            return;
        }
        let final = 0;
        for (let i = 0; i < activeQuestions.length; i++) {
            if (confirmedState[i] && userAnswers[i] === activeQuestions[i].correct) final++;
        }
        const percent = Math.round((final / activeQuestions.length) * 100);
        resultPercentSpan.innerText = percent;
        resultScoreText.innerText = `${final}/${activeQuestions.length}`;
        resultFeedbackMsg.innerText = percent >= 80 ? "🎉 Excellent! Master of Circulation!" : (percent >= 60 ? "👍 Good! Keep studying!" : "📚 Review the material and try again!");
        resultCircle.style.background = `conic-gradient(#2a6f8f ${percent * 3.6}deg, #e0e9f5 0deg)`;
        quizScreen.classList.remove('active');
        resultsScreen.classList.add('active');
    }

    function retakeQuiz() {
        startQuiz();
    }

    function backToStart() {
        startScreen.classList.add('active');
        quizScreen.classList.remove('active');
        resultsScreen.classList.remove('active');
    }

    // Event listeners
    startQuizBtn.onclick = startQuiz;
    prevBtn.onclick = prevQuestion;
    nextBtn.onclick = nextQuestion;
    confirmBtn.onclick = confirmCurrentAnswer;
    finishBtn.onclick = finishQuiz;
    backToStartBtn.onclick = backToStart;
    retakeQuizBtn.onclick = retakeQuiz;
    newQuizBtn.onclick = backToStart;
</script>
</body>
</html>

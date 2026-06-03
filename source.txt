import React, { useState, useEffect, useRef } from 'react';
import { 
  BookOpen, 
  Activity, 
  HelpCircle, 
  CheckSquare, 
  Compass, 
  RefreshCw, 
  Play, 
  Pause, 
  PlusCircle, 
  MinusCircle, 
  Info, 
  AlertTriangle, 
  CheckCircle, 
  ArrowRight,
  Globe
} from 'lucide-react';

// ==========================================
// BILINGUAL CONTENT DICTIONARY
// ==========================================
const content = {
  en: {
    title: "Electric Field (E-Field) Explorer",
    subtitle: "Interactive HKDSE Physics Learning Suite",
    toggleLang: "繁體中文",
    tabs: {
      theory: "Theory & Formulas",
      sim: "Interactive Simulation",
      misconception: "Myth vs. Reality",
      exercise: "HKDSE Exam Prep",
      consolidation: "Consolidation Checklist"
    },
    common: {
      positive: "Positive",
      negative: "Negative",
      charge: "Charge",
      reset: "Reset",
      play: "Resume",
      pause: "Pause",
      clear: "Clear Path",
      voltage: "Voltage",
      distance: "Separation",
      magnitude: "Magnitude",
      direction: "Direction",
      explanation: "Detailed Explanation",
      hint: "Hint",
      correct: "Correct!",
      incorrect: "Incorrect. Try again!",
      checkAnswer: "Check Answer",
      nextQuestion: "Next Question",
      score: "Score",
      completed: "Completed"
    },
    theory: {
      definitionTitle: "1. Concept of Electric Field",
      definitionText: "An electric field is a region in space where an electric charge experiences an electric force. It is used to explain non-contact electrostatic forces.",
      strengthTitle: "2. Electric Field Strength (E)",
      strengthDef: "The electric field strength at a point is defined as the electrostatic force acting per unit positive test charge placed at that point:",
      strengthFormula: "E = \\frac{F}{q}",
      strengthUnit: "Unit: \\text{N C}^{-1} \\text{ or } \\text{V m}^{-1} \\quad (\\text{Vector quantity})",
      strengthDirection: "Direction: The same as the force experienced by a positive test charge (points away from positive charges, towards negative charges).",
      pointChargeTitle: "3. Radial Field of a Point Charge",
      pointChargeText: "By Coulomb's Law, the electric field strength created by a point charge Q at a distance r is given by:",
      pointChargeFormula: "E = \\frac{kQ}{r^2} = \\frac{Q}{4\\pi \\varepsilon_0 r^2}",
      pointChargeConst: "where k \\approx 9.0 \\times 10^9 \\text{ N m}^2 \\text{ C}^{-2} is the Coulomb constant.",
      uniformTitle: "4. Uniform Electric Field between Parallel Plates",
      uniformText: "When two parallel metal plates are connected to a high voltage source V and separated by a small perpendicular distance d, a uniform electric field is created between them (excluding edge effects):",
      uniformFormula: "E = \\frac{V}{d}",
      uniformFeatures: [
        "Field lines are parallel, straight, and equally spaced.",
        "The direction is always from the positive plate to the negative plate.",
        "Field strength is constant at all points inside the plates."
      ],
      superpositionTitle: "5. Principle of Superposition",
      superpositionText: "When multiple charges are present, the net electric field at any point is the vector sum of the individual fields produced by each charge:"
    },
    sim: {
      controls: "Simulation Controls",
      modeSelect: "Field Configuration",
      modePoints: "Two Point Charges",
      modePlates: "Parallel Charged Plates",
      modeImage: "Charge & Grounded Sheet",
      charge1: "Charge 1 (q₁)",
      charge2: "Charge 2 (q₂)",
      plateVoltage: "Plate Surface Charge",
      groundedTitle: "Grounded Plate (Shielding)",
      showLines: "Show Electric Field Lines",
      showVectors: "Show Vector Grid (Arrows)",
      showPotential: "Show Potential Glow (Heatmap)",
      testChargeTitle: "Test Charge Dynamic Lab",
      testChargeDesc: "Spawn a small test charge to observe its trajectory. See how actual motion differs from static electric field lines!",
      spawnPos: "+q Test Charge",
      spawnNeg: "-q Test Charge",
      trajectoryAlert: "Watch closely: When the field is curved, the test charge's trajectory deviates from the static field lines due to inertia (velocity vector vs acceleration vector)!",
      instruction: "💡 Interact with the canvas: Drag charges or spawn test charges directly by clicking on empty space!"
    },
    misconceptions: [
      {
        myth: "Electric field lines are the actual paths/trajectories of moving charges released from rest.",
        reality: "Electric field lines only represent the direction of the electrostatic force (and thus acceleration) at each point. A moving charge has inertia; if the field lines are curved, its velocity vector will deviate from the force vector, causing it to leave the field line path.",
        actionLabel: "Try it in the Simulation: Spawn a test charge in a dipole field and observe how its path diverges from the lines!"
      },
      {
        myth: "The electric field strength is zero at points where no electric field lines are drawn.",
        reality: "Electric field lines are just a visual representation. The electric field is a continuous vector field that exists everywhere in space. The spacing of the lines indicates field strength (dense = strong, sparse = weak).",
        actionLabel: "Look at the simulation: Turn on 'Vector Grid' to see force arrows in the empty spaces between lines!"
      },
      {
        myth: "Electric field strength can be calculated using E = V/d for point charges.",
        reality: "E = V/d is strictly applicable only to uniform electric fields (like between parallel plates). For point charges, the field is non-uniform and varies with 1/r², so the radial field formula must be used.",
        actionLabel: "Compare: See the uniform parallel plate section in Theory notes vs the point charges in the Simulation."
      }
    ],
    exercise: {
      q1: {
        question: "Two point charges, +q and -3q, are placed at x = 0 and x = d respectively on the x-axis. In which region along the x-axis is the net electric field strength equal to zero?",
        options: [
          "A. To the left of the +q charge (x < 0)",
          "B. In between the two charges (0 < x < d)",
          "C. To the right of the -3q charge (x > d)",
          "D. The electric field is never zero anywhere along the x-axis."
        ],
        answer: 0,
        hint: "For the net field to be zero, the individual field vectors from the two charges must be opposite in direction and equal in magnitude. Since the magnitude of -3q is greater than +q, the point must be further from -3q than from +q.",
        explanations: "At x < 0 (left of +q), the field from +q points left, and the field from -3q points right. Because this region is closer to the smaller charge (+q) and farther from the larger charge (-3q), their magnitudes can balance to zero. In between (0 < x < d), both fields point to the right, so they cannot cancel. At x > d, the field is closer to the larger charge -3q, so its field strength will always dominate that of +q."
      },
      q2: {
        question: "Two parallel metal plates are separated by 4.0 cm and connected to a 120 V DC power supply. What is the electric force experienced by an alpha particle (charge = +2e = +3.2 × 10⁻¹⁹ C) placed in the middle of the plates?",
        options: [
          "A. 4.8 × 10⁻¹⁸ N",
          "B. 9.6 × 10⁻¹⁶ N",
          "C. 2.4 × 10⁻¹⁵ N",
          "D. 4.0 × 10⁻¹⁵ N"
        ],
        answer: 1,
        hint: "First, calculate the uniform electric field strength using E = V/d. Make sure to convert cm to meters! Then, use F = qE to find the force.",
        explanations: "1. Convert plate separation: d = 4.0 cm = 0.04 m.\n2. Calculate electric field: E = V / d = 120 / 0.04 = 3000 V/m.\n3. Calculate force: F = q * E = (3.2 × 10⁻¹⁹ C) * 3000 V/m = 9.6 × 10⁻¹⁶ N."
      },
      q3: {
        question: "An electron is projected horizontally with velocity v into a uniform vertical electric field pointing downwards between two horizontal parallel plates. What is the shape of the electron's path inside the plates?",
        options: [
          "A. A straight line pointing downwards.",
          "B. A circular arc curving downwards.",
          "C. A parabolic path curving upwards.",
          "D. A parabolic path curving downwards."
        ],
        answer: 2,
        hint: "Consider the force on the electron. The E-field points downwards. Since the electron is negatively charged, what is the direction of the force? Does this motion resemble projectile motion?",
        explanations: "An electron is negatively charged, so it experiences an electric force opposite to the electric field direction. Since the field points downwards, the force on the electron is upwards. Under a constant upward force, the electron experiences a constant upward acceleration while maintaining its constant horizontal speed. This is mathematically identical to projectile motion, resulting in a parabolic path curving upwards."
      }
    },
    consolidation: {
      compareTitle: "Point Charge Field vs. Uniform Field Comparison",
      cols: ["Feature", "Point Charge Field", "Uniform Electric Field"],
      rows: [
        ["Field Pattern", "Radial (diverging or converging)", "Parallel and equally spaced lines"],
        ["Field Strength Equation", "E = kQ / r² (varies with 1/r²)", "E = V / d (constant everywhere)"],
        ["Symmetry", "Spherical symmetry around the charge", "Planar symmetry between the plates"],
        ["Work Done in moving q", "W = qΔV (potential V varies as 1/r)", "W = qEd (for displacement d along field)"],
        ["HKDSE Exam Trap", "E is NOT constant; cannot use V/d", "Edge effects exist (field bulges at ends)"]
      ],
      checklistTitle: "HKDSE Revision Checklist",
      checklistItems: [
        "I can define electric field strength as electrostatic force per unit positive charge (E = F/q).",
        "I can draw electric field lines for isolated positive/negative charges, dipoles, like charges, and parallel plates.",
        "I understand that the direction of field lines represents the direction of force on a positive charge.",
        "I can apply the principle of superposition to find the net E-field at a point in 1D and 2D layouts.",
        "I can calculate uniform electric fields using E = V/d and solve kinematics problems of charged particles inside.",
        "I understand that field lines and equipotential lines are always mutually perpendicular."
      ]
    }
  },
  zh: {
    title: "電場 (Electric Field) 探索學習器",
    subtitle: "香港中學文憑試 (HKDSE) 物理科互動學習套件",
    toggleLang: "English",
    tabs: {
      theory: "核心理論與公式",
      sim: "互動虛擬實驗室",
      misconception: "DSE 迷思大破解",
      exercise: "DSE 經典模擬題",
      consolidation: "知識整合與清單"
    },
    common: {
      positive: "正電荷",
      negative: "負電荷",
      charge: "電荷",
      reset: "重設",
      play: "繼續模擬",
      pause: "暫停模擬",
      clear: "清除軌跡",
      voltage: "電壓",
      distance: "板間距離",
      magnitude: "大小",
      direction: "方向",
      explanation: "詳細解說",
      hint: "提示",
      correct: "答對了！",
      incorrect: "答案不正確，再試試吧！",
      checkAnswer: "核對答案",
      nextQuestion: "下一題",
      score: "得分",
      completed: "已完成"
    },
    theory: {
      definitionTitle: "1. 電場的概念",
      definitionText: "電場是電荷周圍存在的一種空間狀態。當另一個電荷置於電場中時，會受到靜電力的作用。這是用來解釋「非接觸性力」（超距力）的核心模型。",
      strengthTitle: "2. 電場強度 (E)",
      strengthDef: "空間中某點的電場強度定義為：置於該點的每單位正測試電荷所受到的靜電力：",
      strengthFormula: "E = \\frac{F}{q}",
      strengthUnit: "單位： \\text{N C}^{-1} \\text{ 或 } \\text{V m}^{-1} \\quad (\\text{向量})",
      strengthDirection: "方向：與正測試電荷所受到的靜電力方向相同（背向正電荷，指向負電荷）。",
      pointChargeTitle: "3. 點電荷的輻射狀電場",
      pointChargeText: "根據庫侖定律，一個點電荷 Q 在距離 r 處產生的電場強度為：",
      pointChargeFormula: "E = \\frac{kQ}{r^2} = \\frac{Q}{4\\pi \\varepsilon_0 r^2}",
      pointChargeConst: "其中 k \\approx 9.0 \\times 10^9 \\text{ N m}^2 \\text{ C}^{-2} 為庫侖常數。",
      uniformTitle: "4. 平行金屬板之間的均勻電場",
      uniformText: "當兩塊平行金屬板接駁到高電壓源 V，且垂直相隔距離為 d 時，板與板之間會形成均勻電場（忽略邊緣效應）：",
      uniformFormula: "E = \\frac{V}{d}",
      uniformFeatures: [
        "電場線互相平行、呈直線，且間距均等。",
        "電場線的方向始終由正極板指向負極板。",
        "在板間的任何一點，電場強度（大小和方向）皆保持恆定。"
      ],
      superpositionTitle: "5. 疊加原理 (Superposition Principle)",
      superpositionText: "當有多個電荷存在時，空間中某點的總電場強度是各個電荷單獨在該點產生的電場強度的向量和（Vector Sum）："
    },
    sim: {
      controls: "實驗控制台",
      modeSelect: "選擇電場設置",
      modePoints: "1. 雙點電荷電場",
      modePlates: "2. 平行金屬帶電板",
      modeImage: "3. 點電荷與接地金屬板 (鏡像法)",
      charge1: "電荷 1 (q₁)",
      charge2: "電荷 2 (q₂)",
      plateVoltage: "板面帶電密度",
      groundedTitle: "接地金屬板 (靜電屏蔽)",
      showLines: "顯示電力線",
      showVectors: "顯示電場向量網格 (箭頭)",
      showPotential: "顯示電勢熱圖背景 (Potentials)",
      testChargeTitle: "動態測試電荷實驗",
      testChargeDesc: "發射一個微小的測試電荷以觀察其運動軌跡。看看實際的運動路徑與靜態電場線有何不同！",
      spawnPos: "+q 測試電荷",
      spawnNeg: "-q 測試電荷",
      trajectoryAlert: "密切注意：當電場線呈彎曲狀態時，測試電荷的運動軌跡會因為慣性而偏離電場線（速度向量 vs 加速度向量），這直擊 DSE 核心考點！",
      instruction: "💡 試試在畫布上自由拖曳電荷，或點擊空白地方發射動態測試電荷！"
    },
    misconceptions: [
      {
        myth: "電場線就是釋放之帶電粒子運動的實際軌跡。",
        reality: "電場線只表示粒子在該位置所受靜電力的方向（即加速度方向）。粒子運動時具有慣性；若電場線是彎曲的，粒子速度方向會與受力方向偏離，進而脫離原先的電場線。",
        actionLabel: "在實驗室親自驗證：發射一個測試電荷，觀察在雙電荷場中，其軌跡是如何偏離電場線的！"
      },
      {
        myth: "在沒有畫電場線的地方，電場強度就是零。",
        reality: "電場線只是一種輔助視覺化的工具。電場是連續分佈於整個空間的。電場線的疏密程度代表電場的強弱（密代表強，稀疏代表弱），並不代表無線之處即無電場。",
        actionLabel: "點擊實驗控制台：開啟「電場向量網格」，你會看到沒畫電場線的地方依然佈滿受力箭頭！"
      },
      {
        myth: "對於點電荷的電場強度，我們可以直接套用 E = V/d 進行計算。",
        reality: "公式 E = V/d 僅適用於均勻電場（如平行板之間）。點電荷產生的電場是非均勻電場，強度隨距離二次方反比（1/r²）衰減，必須使用輻射狀電場公式計算。",
        actionLabel: "比較一下：在理論筆記中查看「平行板均勻電場」與實驗室中「點電荷輻射場」的差別。"
      }
    ],
    exercise: {
      q1: {
        question: "兩個點電荷 +q 和 -3q 分別置於 x-軸上的 x = 0 和 x = d 位置。在 x-軸上的哪一個區域，其合電場強度會等於零？",
        options: [
          "A. 在 +q 電荷的左側 (x < 0)",
          "B. 在兩個電荷之間 (0 < x < d)",
          "C. 在 -3q 電荷的右側 (x > d)",
          "D. 在 x-軸上的任何位置，合電場強度都不會是零。"
        ],
        answer: 0,
        hint: "要使合電場強度為零，兩個電荷在該點產生的電場向量必須方向相反、大小相等。由於 -3q 的電量大於 +q，合電場為零的點必定距離較大的電荷 (-3q) 較遠。",
        explanations: "在 x < 0（即 +q 的左側）區域：來自 +q 的電場指向左，來自 -3q 的電場指向右（方向相反）。同時，該區域距離較小電荷 (+q) 較近，距離較大電荷 (-3q) 較遠，因此兩者產生的電場強度可以相互抵消達到零。在板間（0 < x < d），兩電場皆指向右，無法抵消。在 x > d 處，因為距離大電荷 -3q 太近，其強度必定永遠大於 +q，亦無法抵消。"
      },
      q2: {
        question: "兩塊平行金屬板相距 4.0 cm，並接駁到 120 V 的直流電源。一個 alpha 粒子（帶電量 = +2e = +3.2 × 10⁻¹⁹ C）置於板間正中央，它所受到的靜電力是多少？",
        options: [
          "A. 4.8 × 10⁻¹八 N",
          "B. 9.6 × 10⁻¹⁶ N",
          "C. 2.4 × 10⁻¹五 N",
          "D. 4.0 × 10⁻¹五 N"
        ],
        answer: 1,
        hint: "首先，使用均勻電場公式 E = V/d 計算電場強度。注意要把厘米 (cm) 換算成米 (m)！接著利用 F = qE 計算靜電力。",
        explanations: "1. 換算距離：d = 4.0 cm = 0.04 m。\n2. 計算電場強度：E = V / d = 120 / 0.04 = 3000 V/m。\n3. 計算靜電力：F = q * E = (3.2 × 10⁻¹⁹ C) * 3000 V/m = 9.6 × 10⁻¹⁶ N。"
      },
      q3: {
        question: "一個電子以水平速度 v 射入兩塊水平平行金屬板之間，板間存在一指向下方的均勻直立電場。該電子在板間的運動軌跡形狀是甚麼？",
        options: [
          "A. 一條向下偏轉的直線。",
          "B. 一條向下彎曲的圓弧線。",
          "C. 一條向上彎曲的拋物線線條。",
          "D. 一條向下彎曲的拋物線線條。"
        ],
        answer: 2,
        hint: "思考電子受到的力。電場方向向下，電子帶負電，那麼它受力的方向向哪裡？此運動是否與我們學過的拋體運動（Projectile Motion）非常相似？",
        explanations: "電子帶負電，因此受力方向與電場方向相反。既然電場指向下方，電子所受的靜電力即指向正上方。在恆定的向上靜電力作用下，電子會產生恆定的向上加速度，同時保持其恆定的水平初速度運動。這在數學上與「平拋運動」完全相同，因此會形成一條向上彎曲的拋物線軌跡。"
      }
    },
    consolidation: {
      compareTitle: "輻射狀點電荷電場 vs 均勻電場 終極對決",
      cols: ["特徵項目", "點電荷輻射場", "平行板均勻電場"],
      rows: [
        ["電場圖案", "呈發散或收斂的輻射狀", "互相平行且等間距的直線"],
        ["電場強度公式", "E = kQ / r² (與距離二次方反比)", "E = V / d (板間各點完全恆定)"],
        ["對稱性", "圍繞電荷呈球體對稱", "板與板之間呈平面對稱"],
        ["移動電荷作功 W", "W = qΔV (電勢 V 與 1/r成正比)", "W = qEd (d 為沿電場方向的位移)"],
        ["DSE 考生常見陷阱", "電場並非恆定！絕不能使用 V/d 計算", "板邊緣其實有邊緣效應（電場線向外拱）"]
      ],
      checklistTitle: "HKDSE 物理溫習清單 (自我檢測)",
      checklistItems: [
        "I can define electric field strength as electrostatic force per unit positive charge (E = F/q).",
        "I can draw electric field lines for isolated positive/negative charges, dipoles, like charges, and parallel plates.",
        "I understand that the direction of field lines represents the direction of force on a positive charge.",
        "I can apply the principle of superposition to find the net E-field at a point in 1D and 2D layouts.",
        "I can calculate uniform electric fields using E = V/d and solve kinematics problems of charged particles inside.",
        "I understand that field lines and equipotential lines are always mutually perpendicular."
      ]
    }
  }
};

// ==========================================
// GLOBAL KATEX ASYNC SCRIPT LOADER (Solves Concurrent Race Condition)
// ==========================================
let katexLoadingPromise = null;
const loadKatex = () => {
  if (window.katex) return Promise.resolve();
  if (katexLoadingPromise) return katexLoadingPromise;

  katexLoadingPromise = new Promise((resolve) => {
    // Load CSS
    if (!document.getElementById('katex-css')) {
      const link = document.createElement('link');
      link.id = 'katex-css';
      link.rel = 'stylesheet';
      link.href = 'https://cdn.jsdelivr.net/npm/katex@0.16.8/dist/katex.min.css';
      document.head.appendChild(link);
    }

    // Load JS
    if (!document.getElementById('katex-js')) {
      const script = document.createElement('script');
      script.id = 'katex-js';
      script.src = 'https://cdn.jsdelivr.net/npm/katex@0.16.8/dist/katex.min.js';
      script.async = true;
      script.onload = () => resolve();
      document.head.appendChild(script);
    } else {
      const interval = setInterval(() => {
        if (window.katex) {
          clearInterval(interval);
          resolve();
        }
      }, 50);
    }
  });

  return katexLoadingPromise;
};

// ==========================================
// DYNAMIC LATEX RENDERING ENGINE
// ==========================================
const MathFormula = ({ formula, display = false }) => {
  const [katexLoaded, setKatexLoaded] = useState(false);
  const containerRef = useRef(null);

  useEffect(() => {
    let isMounted = true;
    loadKatex().then(() => {
      if (isMounted) {
        setKatexLoaded(true);
      }
    });
    return () => {
      isMounted = false;
    };
  }, []);

  useEffect(() => {
    if (katexLoaded && window.katex && containerRef.current) {
      try {
        window.katex.render(formula, containerRef.current, {
          displayMode: display,
          throwOnError: false
        });
      } catch (err) {
        containerRef.current.textContent = formula;
      }
    }
  }, [formula, katexLoaded, display]);

  return <span ref={containerRef} className={display ? "block my-3 text-center text-lg overflow-x-auto py-1" : "inline-block font-serif"}>{formula}</span>;
};

// ==========================================
// MAIN COMPONENT DEFINITION
// ==========================================
export default function App() {
  const [lang, setLang] = useState('en'); // Use English ('en') as default
  const [activeTab, setActiveTab] = useState('theory');

  // Multi-choice state
  const [exerciseProgress, setExerciseProgress] = useState({
    q1: { selected: null, isChecked: false },
    q2: { selected: null, isChecked: false },
    q3: { selected: null, isChecked: false }
  });

  // Checklist state
  const [checkedItems, setCheckedItems] = useState([false, false, false, false, false, false]);

  // Simulation Layout Mode: 'points' | 'plates' | 'image'
  const [simMode, setSimMode] = useState('points');

  // Simulation physics parameters
  const [q1, setQ1] = useState(3); // Charge 1 (also controls Plate Voltage or Real charge value)
  const [q2, setQ2] = useState(-3); // Charge 2 (used only in 'points' mode)
  const [showLines, setShowLines] = useState(true);
  const [showVectors, setShowVectors] = useState(false);
  const [showPotential, setShowPotential] = useState(true);

  // Position of charges
  const [p1, setP1] = useState({ x: 180, y: 200 });
  const [p2, setP2] = useState({ x: 420, y: 200 });

  // Test charge simulation state
  const [testCharge, setTestCharge] = useState({
    x: 0,
    y: 0,
    vx: 0,
    vy: 0,
    q: 1, // +1 or -1
    m: 2, // arbitrary mass
    active: false,
    trail: []
  });
  const [isPlaying, setIsPlaying] = useState(true);

  const canvasRef = useRef(null);
  const isDraggingRef = useRef(null); // 'q1' or 'q2' or null

  const currentContent = content[lang];

  // Reset the dynamic test charge whenever setup switches to avoid glitches
  useEffect(() => {
    setTestCharge(prev => ({ ...prev, active: false, trail: [] }));
    if (simMode === 'image') {
      // Force real charge to left side of the vertical plate
      setP1(p => ({ x: Math.min(270, p.x), y: p.y }));
    }
  }, [simMode]);

  // ==========================================
  // PHYSICS SIMULATION RENDER LOOP
  // ==========================================
  // Compute Electric Field E = (Ex, Ey) at point (x, y)
  const getEFieldAt = (x, y, charge1Val, charge2Val, pos1, pos2, mode) => {
    let Ex = 0;
    let Ey = 0;
    const kScale = 80000; // proportionality factor

    if (mode === 'points') {
      // Contribution from charge 1
      if (charge1Val !== 0) {
        const dx1 = x - pos1.x;
        const dy1 = y - pos1.y;
        const r1_sq = dx1 * dx1 + dy1 * dy1;
        const r1 = Math.sqrt(r1_sq);
        if (r1 > 15) {
          const E1 = (kScale * charge1Val) / r1_sq;
          Ex += E1 * (dx1 / r1);
          Ey += E1 * (dy1 / r1);
        }
      }

      // Contribution from charge 2
      if (charge2Val !== 0) {
        const dx2 = x - pos2.x;
        const dy2 = y - pos2.y;
        const r2_sq = dx2 * dx2 + dy2 * dy2;
        const r2 = Math.sqrt(r2_sq);
        if (r2 > 15) {
          const E2 = (kScale * charge2Val) / r2_sq;
          Ex += E2 * (dx2 / r2);
          Ey += E2 * (dy2 / r2);
        }
      }
    } else if (mode === 'plates') {
      // Parallel plates: positive plate on top (y = 125), negative on bottom (y = 275)
      // Represented elegantly using 8 discrete point charges for perfect superposition & fringe effects
      const numCharges = 8;
      const yTop = 125;
      const yBot = 275;
      const xStart = 150;
      const xEnd = 450;
      const step = (xEnd - xStart) / (numCharges - 1);
      const plateStrength = charge1Val * 0.4; // Controlled by slider q1

      for (let i = 0; i < numCharges; i++) {
        const cx = xStart + i * step;

        // Top (+) Plate discrete charges
        const dxTop = x - cx;
        const dyTop = y - yTop;
        const rTop_sq = dxTop * dxTop + dyTop * dyTop;
        const rTop = Math.sqrt(rTop_sq);
        if (rTop > 8) {
          const E = (kScale * plateStrength) / rTop_sq;
          Ex += E * (dxTop / rTop);
          Ey += E * (dyTop / rTop);
        }

        // Bottom (-) Plate discrete charges
        const dxBot = x - cx;
        const dyBot = y - yBot;
        const rBot_sq = dxBot * dxBot + dyBot * dyBot;
        const rBot = Math.sqrt(rBot_sq);
        if (rBot > 8) {
          const E = (kScale * (-plateStrength)) / rBot_sq;
          Ex += E * (dxBot / rBot);
          Ey += E * (dyBot / rBot);
        }
      }
    } else if (mode === 'image') {
      // Grounded Conducting Plate at x = 300 (Vertical Sheet)
      // Region x >= 300 has ZERO field (shielded)
      if (x >= 300) {
        return { Ex: 0, Ey: 0 };
      }

      if (charge1Val !== 0) {
        // Real Charge on the left
        const dx1 = x - pos1.x;
        const dy1 = y - pos1.y;
        const r1_sq = dx1 * dx1 + dy1 * dy1;
        const r1 = Math.sqrt(r1_sq);
        if (r1 > 15) {
          const E1 = (kScale * charge1Val) / r1_sq;
          Ex += E1 * (dx1 / r1);
          Ey += E1 * (dy1 / r1);
        }

        // Image Charge on the right (Mirrored position, opposite sign)
        const imgX = 600 - pos1.x;
        const imgY = pos1.y;
        const dxImg = x - imgX;
        const dyImg = y - imgY;
        const rImg_sq = dxImg * dxImg + dyImg * dyImg;
        const rImg = Math.sqrt(rImg_sq);
        if (rImg > 15) {
          const EImg = (kScale * (-charge1Val)) / rImg_sq;
          Ex += EImg * (dxImg / rImg);
          Ey += EImg * (dyImg / rImg);
        }
      }
    }

    return { Ex, Ey };
  };

  // Runge-Kutta / Euler-Cromer dynamic update for Test Charge
  useEffect(() => {
    if (!testCharge.active || !isPlaying) return;

    let frameId;
    const updatePhysics = () => {
      setTestCharge(prev => {
        if (!prev.active) return prev;

        const field = getEFieldAt(prev.x, prev.y, q1, q2, p1, p2, simMode);
        
        // Force F = q * E
        const forceScale = 0.00015;
        const Fx = prev.q * field.Ex * forceScale;
        const Fy = prev.q * field.Ey * forceScale;

        // Accel a = F/m
        const ax = Fx / prev.m;
        const ay = Fy / prev.m;

        // New Velocities
        const vx_new = prev.vx + ax;
        const vy_new = prev.vy + ay;

        // New positions
        const x_new = prev.x + vx_new;
        const y_new = prev.y + vy_new;

        // Dynamic Collision Checks
        let collision = false;
        if (simMode === 'points') {
          const d1 = Math.hypot(x_new - p1.x, y_new - p1.y);
          const d2 = Math.hypot(x_new - p2.x, y_new - p2.y);
          if (d1 < 16 || d2 < 16) collision = true;
        } else if (simMode === 'plates') {
          // Check top and bottom plates bounding areas
          if (y_new >= 115 && y_new <= 125 && x_new >= 140 && x_new <= 460) collision = true;
          if (y_new >= 275 && y_new <= 285 && x_new >= 140 && x_new <= 460) collision = true;
        } else if (simMode === 'image') {
          const d1 = Math.hypot(x_new - p1.x, y_new - p1.y);
          if (d1 < 16 || x_new >= 297) collision = true; // terminate when hitting plate at x = 300
        }

        const outOfBounds = x_new < 0 || x_new > 600 || y_new < 0 || y_new > 400;

        if (collision || outOfBounds) {
          return { ...prev, active: false };
        }

        const updatedTrail = [...prev.trail, { x: x_new, y: y_new }];
        if (updatedTrail.length > 150) updatedTrail.shift();

        return {
          ...prev,
          x: x_new,
          y: y_new,
          vx: vx_new,
          vy: vy_new,
          trail: updatedTrail
        };
      });

      frameId = requestAnimationFrame(updatePhysics);
    };

    frameId = requestAnimationFrame(updatePhysics);
    return () => cancelAnimationFrame(frameId);
  }, [testCharge.active, isPlaying, q1, q2, p1, p2, simMode]);

  // Main canvas rendering
  useEffect(() => {
    const canvas = canvasRef.current;
    if (!canvas) return;
    const ctx = canvas.getContext('2d');
    const width = canvas.width;
    const height = canvas.height;

    // Helper functions for math scaling inside canvas render loop
    const log15 = (val) => Math.log(val) / Math.log(1.5);

    // 1. Clear background
    ctx.fillStyle = '#0f172a'; // tailwind slate-900
    ctx.fillRect(0, 0, width, height);

    // 2. Draw Potential Heatmap glow (fast simulation)
    if (showPotential) {
      const coarseGrid = 8;
      for (let x = 0; x < width; x += coarseGrid) {
        for (let y = 0; y < height; y += coarseGrid) {
          let V = 0;
          const kPot = 450; // visual scaling
          
          if (simMode === 'points') {
            if (q1 !== 0) {
              const r1 = Math.hypot(x - p1.x, y - p1.y);
              V += (kPot * q1) / Math.max(r1, 20);
            }
            if (q2 !== 0) {
              const r2 = Math.hypot(x - p2.x, y - p2.y);
              V += (kPot * q2) / Math.max(r2, 20);
            }
          } else if (simMode === 'plates') {
            const numCharges = 8;
            const yTop = 125;
            const yBot = 275;
            const xStart = 150;
            const xEnd = 450;
            const step = (xEnd - xStart) / (numCharges - 1);
            const plateStrength = q1 * 0.4;
            for (let i = 0; i < numCharges; i++) {
              const cx = xStart + i * step;
              const rTop = Math.hypot(x - cx, y - yTop);
              V += (kPot * plateStrength) / Math.max(rTop, 15);
              const rBot = Math.hypot(x - cx, y - yBot);
              V += (kPot * (-plateStrength)) / Math.max(rBot, 15);
            }
          } else if (simMode === 'image') {
            if (x >= 300) {
              V = 0;
            } else if (q1 !== 0) {
              const r1 = Math.hypot(x - p1.x, y - p1.y);
              V += (kPot * q1) / Math.max(r1, 20);
              const imgX = 600 - p1.x;
              const imgY = p1.y;
              const rImg = Math.hypot(x - imgX, y - imgY);
              V += (kPot * (-q1)) / Math.max(rImg, 20);
            }
          }

          if (V !== 0) {
            const alpha = Math.min(Math.abs(V) / 40, 0.45);
            ctx.fillStyle = V > 0 
              ? `rgba(239, 68, 68, ${alpha})` 
              : `rgba(59, 130, 246, ${alpha})`; 
            ctx.fillRect(x, y, coarseGrid, coarseGrid);
          }
        }
      }
    }

    // 3. Draw Vector Arrows grid
    if (showVectors) {
      const spacing = 35;
      ctx.strokeStyle = 'rgba(255, 255, 255, 0.18)';
      ctx.fillStyle = 'rgba(255, 255, 255, 0.25)';
      ctx.lineWidth = 1;

      for (let x = spacing / 2; x < width; x += spacing) {
        for (let y = spacing / 2; y < height; y += spacing) {
          // Skip if too close to point charges
          if (simMode === 'points') {
            if (Math.hypot(x - p1.x, y - p1.y) < 25 || Math.hypot(x - p2.x, y - p2.y) < 25) continue;
          } else if (simMode === 'plates') {
            if (y >= 115 && y <= 135 && x >= 140 && x <= 460) continue;
            if (y >= 265 && y <= 285 && x >= 140 && x <= 460) continue;
          } else if (simMode === 'image') {
            if (Math.hypot(x - p1.x, y - p1.y) < 25 || Math.abs(x - 300) < 10) continue;
          }

          const f = getEFieldAt(x, y, q1, q2, p1, p2, simMode);
          const mag = Math.hypot(f.Ex, f.Ey);
          if (mag < 0.05) continue;

          const dx = f.Ex / mag;
          const dy = f.Ey / mag;

          const arrowLen = Math.min(18, log15(1 + mag) * 1.5 + 4);

          ctx.beginPath();
          ctx.moveTo(x - dx * (arrowLen / 2), y - dy * (arrowLen / 2));
          ctx.lineTo(x + dx * (arrowLen / 2), y + dy * (arrowLen / 2));
          ctx.stroke();

          const headLen = 4;
          ctx.beginPath();
          ctx.moveTo(x + dx * (arrowLen / 2), y + dy * (arrowLen / 2));
          ctx.lineTo(
            x + dx * (arrowLen / 2) - headLen * (dx + dy), 
            y + dy * (arrowLen / 2) - headLen * (dy - dx)
          );
          ctx.lineTo(
            x + dx * (arrowLen / 2) - headLen * (dx - dy), 
            y + dy * (arrowLen / 2) - headLen * (dy + dx)
          );
          ctx.closePath();
          ctx.fill();
        }
      }
    }

    // 4. Draw Electric Field Lines (Tracing Algorithm)
    if (showLines) {
      const stepSize = 5;
      const maxSteps = 160;
      const rStart = 15;

      const charges = [];
      if (simMode === 'points') {
        if (q1 !== 0) charges.push({ q: q1, x: p1.x, y: p1.y });
        if (q2 !== 0) charges.push({ q: q2, x: p2.x, y: p2.y });
      } else if (simMode === 'image') {
        if (q1 !== 0) charges.push({ q: q1, x: p1.x, y: p1.y });
      } else if (simMode === 'plates') {
        // Parallel plates: Generate uniform line start points along the top positive plate
        const numLines = 9;
        const xStart = 150;
        const xEnd = 450;
        const step = (xEnd - xStart) / (numLines - 1);
        const isPos = q1 >= 0;

        for (let i = 0; i < numLines; i++) {
          const sx = xStart + i * step;
          const sy = isPos ? 128 : 272; // Start just below top or above bottom plate
          charges.push({ q: isPos ? 1 : -1, x: sx, y: sy, isPlateLine: true });
        }
      }

      ctx.lineWidth = 1.4;

      charges.forEach(c => {
        if (c.isPlateLine) {
          // Plates Tracing
          let x = c.x;
          let y = c.y;
          const path = [{ x, y }];
          let step = 0;
          const isPositive = c.q > 0;

          while (step < maxSteps) {
            const f = getEFieldAt(x, y, q1, q2, p1, p2, simMode);
            const mag = Math.hypot(f.Ex, f.Ey);
            if (mag < 0.1) break;

            const stepDirectionX = (isPositive ? f.Ex : -f.Ex) / mag;
            const stepDirectionY = (isPositive ? f.Ey : -f.Ey) / mag;

            x += stepDirectionX * stepSize;
            y += stepDirectionY * stepSize;

            path.push({ x, y });

            if (x < -10 || x > width + 10 || y < -10 || y > height + 10) break;
            
            // Terminate on plates
            if (isPositive && y >= 272) break;
            if (!isPositive && y <= 128) break;

            step++;
          }

          // Draw traced plate line
          ctx.strokeStyle = isPositive ? 'rgba(147, 197, 253, 0.4)' : 'rgba(248, 113, 113, 0.4)';
          ctx.beginPath();
          ctx.moveTo(path[0].x, path[0].y);
          for (let j = 1; j < path.length; j++) {
            ctx.lineTo(path[j].x, path[j].y);
          }
          ctx.stroke();

          // Arrow head
          if (path.length > 8) {
            const midIndex = Math.floor(path.length * 0.5);
            const pMid = path[midIndex];
            const pNext = path[midIndex + 1];
            const angleMid = Math.atan2(pNext.y - pMid.y, pNext.x - pMid.x);
            const finalAngle = isPositive ? angleMid : angleMid + Math.PI;

            ctx.fillStyle = isPositive ? '#93c5fd' : '#f87171';
            ctx.beginPath();
            ctx.moveTo(pMid.x, pMid.y);
            ctx.lineTo(pMid.x - 7 * Math.cos(finalAngle - 0.35), pMid.y - 7 * Math.sin(finalAngle - 0.35));
            ctx.lineTo(pMid.x - 7 * Math.cos(finalAngle + 0.35), pMid.y - 7 * Math.sin(finalAngle + 0.35));
            ctx.closePath();
            ctx.fill();
          }
        } else {
          // Radial Point Charge / Image Tracing
          const lineCount = Math.min(24, Math.abs(c.q) * 4);
          if (lineCount === 0) return;

          const isPositive = c.q > 0;

          for (let i = 0; i < lineCount; i++) {
            const angle = (i * 2 * Math.PI) / lineCount;
            let x = c.x + rStart * Math.cos(angle);
            let y = c.y + rStart * Math.sin(angle);
            const path = [{ x, y }];

            let step = 0;
            let hitOther = false;

            while (step < maxSteps) {
              const f = getEFieldAt(x, y, q1, q2, p1, p2, simMode);
              const mag = Math.hypot(f.Ex, f.Ey);
              if (mag < 0.1) break;

              const stepDirectionX = (isPositive ? f.Ex : -f.Ex) / mag;
              const stepDirectionY = (isPositive ? f.Ey : -f.Ey) / mag;

              x += stepDirectionX * stepSize;
              y += stepDirectionY * stepSize;

              path.push({ x, y });

              if (x < -10 || x > width + 10 || y < -10 || y > height + 10) break;

              // Terminate at grounded conducting plate
              if (simMode === 'image' && x >= 300) {
                break;
              }

              for (let oc of charges) {
                if (oc !== c && !oc.isPlateLine) {
                  const d = Math.hypot(x - oc.x, y - oc.y);
                  if (d < rStart) {
                    hitOther = true;
                    break;
                  }
                }
              }
              if (hitOther) break;

              step++;
            }

            ctx.strokeStyle = isPositive ? 'rgba(147, 197, 253, 0.4)' : 'rgba(248, 113, 113, 0.4)';
            ctx.beginPath();
            ctx.moveTo(path[0].x, path[0].y);
            for (let j = 1; j < path.length; j++) {
              ctx.lineTo(path[j].x, path[j].y);
            }
            ctx.stroke();

            if (path.length > 10) {
              const midIndex = Math.floor(path.length * 0.45);
              const pMid = path[midIndex];
              const pNext = path[midIndex + 1];
              const angleMid = Math.atan2(pNext.y - pMid.y, pNext.x - pMid.x);
              const finalAngle = isPositive ? angleMid : angleMid + Math.PI;

              ctx.fillStyle = isPositive ? '#93c5fd' : '#f87171';
              ctx.beginPath();
              ctx.moveTo(pMid.x, pMid.y);
              ctx.lineTo(pMid.x - 7 * Math.cos(finalAngle - 0.35), pMid.y - 7 * Math.sin(finalAngle - 0.35));
              ctx.lineTo(pMid.x - 7 * Math.cos(finalAngle + 0.35), pMid.y - 7 * Math.sin(finalAngle + 0.35));
              ctx.closePath();
              ctx.fill();
            }
          }
        }
      });
    }

    // 5. Drawing Physical Layout Overlays (Plates / Conducting Sheet)
    if (simMode === 'points') {
      if (q1 !== 0) drawChargeNode(ctx, p1.x, p1.y, q1, "q₁");
      if (q2 !== 0) drawChargeNode(ctx, p2.x, p2.y, q2, "q₂");
    } else if (simMode === 'plates') {
      const plateStrength = q1;
      
      // Top Plate
      ctx.fillStyle = plateStrength >= 0 ? '#ef4444' : '#3b82f6';
      ctx.beginPath();
      ctx.roundRect ? ctx.roundRect(140, 115, 320, 10, 4) : ctx.rect(140, 115, 320, 10);
      ctx.fill();
      ctx.strokeStyle = '#ffffff';
      ctx.lineWidth = 1.5;
      ctx.stroke();

      ctx.fillStyle = '#ffffff';
      ctx.font = 'bold 9px sans-serif';
      ctx.textAlign = 'center';
      ctx.textBaseline = 'middle';
      for (let i = 150; i <= 450; i += 30) {
        ctx.fillText(plateStrength >= 0 ? "+" : "-", i, 120);
      }

      // Bottom Plate
      ctx.fillStyle = plateStrength >= 0 ? '#3b82f6' : '#ef4444';
      ctx.beginPath();
      ctx.roundRect ? ctx.roundRect(140, 275, 320, 10, 4) : ctx.rect(140, 275, 320, 10);
      ctx.fill();
      ctx.strokeStyle = '#ffffff';
      ctx.lineWidth = 1.5;
      ctx.stroke();

      for (let i = 150; i <= 450; i += 30) {
        ctx.fillText(plateStrength >= 0 ? "-" : "+", i, 280);
      }

      ctx.fillStyle = '#94a3b8';
      ctx.font = '10px sans-serif';
      ctx.fillText(plateStrength >= 0 ? "Anode (+)" : "Cathode (-)", 300, 100);
      ctx.fillText(plateStrength >= 0 ? "Cathode (-)" : "Anode (+)", 300, 300);

    } else if (simMode === 'image') {
      // Draggable left real charge q1
      if (q1 !== 0) drawChargeNode(ctx, p1.x, p1.y, q1, "q₁");

      // Vertical Conducting grounded metal plate at x = 300
      ctx.strokeStyle = '#64748b'; // slate-500 gray
      ctx.lineWidth = 6;
      ctx.beginPath();
      ctx.moveTo(300, 30);
      ctx.lineTo(300, 370);
      ctx.stroke();

      // Grounding symbol at the bottom
      ctx.strokeStyle = '#64748b';
      ctx.lineWidth = 2;
      ctx.beginPath();
      ctx.moveTo(300, 360);
      ctx.lineTo(285, 360);
      ctx.moveTo(285, 360);
      ctx.lineTo(285, 370);
      ctx.stroke();

      ctx.beginPath();
      ctx.moveTo(275, 370); ctx.lineTo(295, 370);
      ctx.moveTo(278, 374); ctx.lineTo(292, 374);
      ctx.moveTo(281, 378); ctx.lineTo(289, 378);
      ctx.stroke();

      ctx.fillStyle = '#94a3b8';
      ctx.font = '10px sans-serif';
      ctx.textAlign = 'left';
      ctx.fillText(currentContent.sim.groundedTitle || "Grounded Sheet", 312, 50);
    }

    // 6. Draw dynamic moving Test Charge
    if (testCharge.active) {
      if (testCharge.trail.length > 1) {
        ctx.strokeStyle = testCharge.q > 0 ? 'rgba(34, 197, 94, 0.5)' : 'rgba(168, 85, 247, 0.5)';
        ctx.lineWidth = 3;
        ctx.beginPath();
        ctx.moveTo(testCharge.trail[0].x, testCharge.trail[0].y);
        for (let i = 1; i < testCharge.trail.length; i++) {
          ctx.lineTo(testCharge.trail[i].x, testCharge.trail[i].y);
        }
        ctx.stroke();
      }

      ctx.fillStyle = testCharge.q > 0 ? '#22c55e' : '#a855f7';
      ctx.beginPath();
      ctx.arc(testCharge.x, testCharge.y, 8, 0, 2 * Math.PI);
      ctx.fill();
      ctx.strokeStyle = '#ffffff';
      ctx.lineWidth = 1.5;
      ctx.stroke();

      ctx.fillStyle = '#ffffff';
      ctx.font = 'bold 10px sans-serif';
      ctx.textAlign = 'center';
      ctx.textBaseline = 'middle';
      ctx.fillText(testCharge.q > 0 ? "+" : "-", testCharge.x, testCharge.y);
    }

  }, [q1, q2, p1, p2, showLines, showVectors, showPotential, testCharge, activeTab, simMode, lang]);

  // Helper drawing tool for source charges
  const drawChargeNode = (ctx, x, y, value, name) => {
    const radius = 16;
    const isPos = value > 0;

    const grad = ctx.createRadialGradient(x, y, radius * 0.4, x, y, radius * 2);
    grad.addColorStop(0, isPos ? 'rgba(239, 68, 68, 0.35)' : 'rgba(59, 130, 246, 0.35)');
    grad.addColorStop(1, 'rgba(15, 23, 42, 0)');
    ctx.fillStyle = grad;
    ctx.beginPath();
    ctx.arc(x, y, radius * 2, 0, 2 * Math.PI);
    ctx.fill();

    ctx.fillStyle = isPos ? '#ef4444' : '#3b82f6';
    ctx.beginPath();
    ctx.arc(x, y, radius, 0, 2 * Math.PI);
    ctx.fill();
    ctx.strokeStyle = '#ffffff';
    ctx.lineWidth = 2;
    ctx.stroke();

    ctx.fillStyle = '#ffffff';
    ctx.font = 'bold 11px sans-serif';
    ctx.textAlign = 'center';
    ctx.textBaseline = 'middle';
    const textVal = `${value > 0 ? "+" : ""}${value}`;
    ctx.fillText(textVal, x, y - 1);

    ctx.fillStyle = '#94a3b8';
    ctx.font = '10px sans-serif';
    ctx.fillText(name, x, y + 26);
  };

  // ==========================================
  // CANVAS INTERACTIVE DRAG-AND-DROP EVENT HANDLERS
  // ==========================================
  const handleCanvasMouseDown = (e) => {
    const canvas = canvasRef.current;
    if (!canvas) return;
    const rect = canvas.getBoundingClientRect();
    const scaleX = 600 / rect.width;
    const scaleY = 400 / rect.height;
    
    const mouseX = (e.clientX - rect.left) * scaleX;
    const mouseY = (e.clientY - rect.top) * scaleY;

    if (simMode === 'points') {
      const dist1 = Math.hypot(mouseX - p1.x, mouseY - p1.y);
      if (dist1 < 35) {
        isDraggingRef.current = 'q1';
        return;
      }

      const dist2 = Math.hypot(mouseX - p2.x, mouseY - p2.y);
      if (dist2 < 35) {
        isDraggingRef.current = 'q2';
        return;
      }
    } else if (simMode === 'image') {
      // In grounded metal plate mode, only q1 can be dragged
      const dist1 = Math.hypot(mouseX - p1.x, mouseY - p1.y);
      if (dist1 < 35) {
        isDraggingRef.current = 'q1';
        return;
      }
    } else if (simMode === 'plates') {
      // Plates configuration is static (cannot drag plates directly)
    }

    spawnTestChargeAt(mouseX, mouseY, testCharge.q);
  };

  const handleCanvasMouseMove = (e) => {
    if (!isDraggingRef.current) return;
    const canvas = canvasRef.current;
    if (!canvas) return;
    const rect = canvas.getBoundingClientRect();
    const scaleX = 600 / rect.width;
    const scaleY = 400 / rect.height;

    const mouseX = Math.max(10, Math.min(590, (e.clientX - rect.left) * scaleX));
    const mouseY = Math.max(10, Math.min(390, (e.clientY - rect.top) * scaleY));

    if (isDraggingRef.current === 'q1') {
      // Shielding/Grounded plate constraint: q1 must stay on the left side (x < 270)
      const finalX = simMode === 'image' ? Math.min(270, mouseX) : mouseX;
      setP1({ x: finalX, y: mouseY });
    } else if (isDraggingRef.current === 'q2' && simMode === 'points') {
      setP2({ x: mouseX, y: mouseY });
    }
  };

  const handleCanvasMouseUp = () => {
    isDraggingRef.current = null;
  };

  const handleCanvasTouchStart = (e) => {
    if (e.touches.length === 0) return;
    const canvas = canvasRef.current;
    if (!canvas) return;
    const touch = e.touches[0];
    const rect = canvas.getBoundingClientRect();
    const scaleX = 600 / rect.width;
    const scaleY = 400 / rect.height;

    const touchX = (touch.clientX - rect.left) * scaleX;
    const touchY = (touch.clientY - rect.top) * scaleY;

    if (simMode === 'points') {
      const dist1 = Math.hypot(touchX - p1.x, touchY - p1.y);
      if (dist1 < 40) {
        isDraggingRef.current = 'q1';
        e.preventDefault();
        return;
      }

      const dist2 = Math.hypot(touchX - p2.x, touchY - p2.y);
      if (dist2 < 40) {
        isDraggingRef.current = 'q2';
        e.preventDefault();
        return;
      }
    } else if (simMode === 'image') {
      const dist1 = Math.hypot(touchX - p1.x, touchY - p1.y);
      if (dist1 < 40) {
        isDraggingRef.current = 'q1';
        e.preventDefault();
        return;
      }
    }
  };

  const handleCanvasTouchMove = (e) => {
    if (!isDraggingRef.current || e.touches.length === 0) return;
    const canvas = canvasRef.current;
    if (!canvas) return;
    const touch = e.touches[0];
    const rect = canvas.getBoundingClientRect();
    const scaleX = 600 / rect.width;
    const scaleY = 400 / rect.height;

    const touchX = Math.max(10, Math.min(590, (touch.clientX - rect.left) * scaleX));
    const touchY = Math.max(10, Math.min(390, (touch.clientY - rect.top) * scaleY));

    if (isDraggingRef.current === 'q1') {
      const finalX = simMode === 'image' ? Math.min(270, touchX) : touchX;
      setP1({ x: finalX, y: touchY });
    } else if (isDraggingRef.current === 'q2' && simMode === 'points') {
      setP2({ x: touchX, y: touchY });
    }
    e.preventDefault();
  };

  // Spawning dynamic tracking test charge
  const spawnTestChargeAt = (x, y, sign) => {
    // If in plates mode, constrain spawn outside plates to avoid immediate termination
    if (simMode === 'plates' && ((y >= 115 && y <= 125) || (y >= 275 && y <= 285)) && x >= 140 && x <= 460) {
      return;
    }
    // If image mode, constrain to left side
    if (simMode === 'image' && x >= 300) {
      return;
    }

    setTestCharge({
      x: x,
      y: y,
      vx: 0,
      vy: 0,
      q: sign,
      m: 2.2,
      active: true,
      trail: [{ x, y }]
    });
  };

  // Reset physics simulation state
  const handleResetSim = () => {
    setQ1(3);
    setQ2(-3);
    setP1({ x: 180, y: 200 });
    setP2({ x: 420, y: 200 });
    setTestCharge({
      x: 0,
      y: 0,
      vx: 0,
      vy: 0,
      q: 1,
      m: 2,
      active: false,
      trail: []
    });
  };

  // Switch to simulation tab and configure preset layout
  const handleTryInSim = (mythId) => {
    setActiveTab('sim');
    if (mythId === 0) {
      setSimMode('points');
      setQ1(4);
      setQ2(4);
      setP1({ x: 180, y: 200 });
      setP2({ x: 420, y: 200 });
      setTimeout(() => {
        spawnTestChargeAt(300, 110, 1);
      }, 300);
    } else if (mythId === 1) {
      setSimMode('points');
      setQ1(3);
      setQ2(-3);
      setShowVectors(true);
      setShowLines(false);
    } else if (mythId === 2) {
      setSimMode('plates');
      setQ1(4);
    }
  };

  // ==========================================
  // EXERCISES ANSWER CHECKING UTILS
  // ==========================================
  const handleSelectOption = (qKey, optionIndex) => {
    if (exerciseProgress[qKey].isChecked) return; 
    setExerciseProgress(prev => ({
      ...prev,
      [qKey]: { ...prev[qKey], selected: optionIndex }
    }));
  };

  const handleCheckAnswer = (qKey) => {
    setExerciseProgress(prev => ({
      ...prev,
      [qKey]: { ...prev[qKey], isChecked: true }
    }));
  };

  const handleResetExercise = (qKey) => {
    setExerciseProgress(prev => ({
      ...prev,
      [qKey]: { selected: null, isChecked: false }
    }));
  };

  // Calculate score total
  const totalCorrect = Object.keys(exerciseProgress).reduce((acc, cur) => {
    const qObj = exerciseProgress[cur];
    const isCorrect = qObj.isChecked && qObj.selected === currentContent.exercise[cur].answer;
    return acc + (isCorrect ? 1 : 0);
  }, 0);

  // Toggle revision list checkbox items
  const handleToggleChecklist = (index) => {
    const nextList = [...checkedItems];
    nextList[index] = !nextList[index];
    setCheckedItems(nextList);
  };

  return (
    <div className="min-h-screen bg-slate-950 text-slate-100 flex flex-col font-sans selection:bg-indigo-500 selection:text-white">
      
      {/* ==========================================
          HEADER SECTION
          ========================================== */}
      <header className="border-b border-slate-800 bg-slate-900/80 backdrop-blur sticky top-0 z-50 px-4 py-3 shadow-md">
        <div className="max-w-6xl mx-auto flex flex-col sm:flex-row justify-between items-center gap-3">
          <div className="flex items-center gap-3">
            <div className="p-2 bg-indigo-600 rounded-lg text-white shadow-lg shadow-indigo-500/20">
              <Compass className="w-6 h-6 animate-spin-slow" />
            </div>
            <div>
              <h1 className="text-xl md:text-2xl font-bold tracking-tight bg-gradient-to-r from-indigo-400 via-blue-400 to-emerald-400 bg-clip-text text-transparent">
                {currentContent.title}
              </h1>
              <p className="text-xs text-slate-400 mt-0.5">{currentContent.subtitle}</p>
            </div>
          </div>
          
          <button
            onClick={() => setLang(l => l === 'en' ? 'zh' : 'en')}
            className="flex items-center gap-1.5 px-3.5 py-1.5 rounded-full text-xs font-semibold bg-slate-800 hover:bg-slate-700 active:scale-95 transition-all text-slate-200 border border-slate-700"
          >
            <Globe className="w-3.5 h-3.5 text-indigo-400" />
            {currentContent.toggleLang}
          </button>
        </div>
      </header>

      {/* ==========================================
          TAB BAR CONTROLLERS
          ========================================== */}
      <div className="bg-slate-900 border-b border-slate-800 sticky top-[69px] z-40 shadow-sm overflow-x-auto scrollbar-none">
        <div className="max-w-6xl mx-auto px-4 flex">
          {Object.entries(currentContent.tabs).map(([key, label]) => {
            const isActive = activeTab === key;
            return (
              <button
                key={key}
                onClick={() => setActiveTab(key)}
                className={`py-3.5 px-5 font-semibold text-sm border-b-2 transition-all whitespace-nowrap flex items-center gap-2 ${
                  isActive 
                    ? 'border-indigo-500 text-indigo-400 bg-indigo-950/20' 
                    : 'border-transparent text-slate-400 hover:text-slate-200 hover:bg-slate-850'
                }`}
              >
                {key === 'theory' && <BookOpen className="w-4 h-4" />}
                {key === 'sim' && <Activity className="w-4 h-4" />}
                {key === 'misconception' && <AlertTriangle className="w-4 h-4" />}
                {key === 'exercise' && <HelpCircle className="w-4 h-4" />}
                {key === 'consolidation' && <CheckSquare className="w-4 h-4" />}
                {label}
              </button>
            );
          })}
        </div>
      </div>

      {/* ==========================================
          MAIN AREA CONTENT
          ========================================== */}
      <main className="flex-1 max-w-6xl w-full mx-auto p-4 md:py-8">
        
        {/* TAB 1: THEORY TAB */}
        {activeTab === 'theory' && (
          <div className="grid grid-cols-1 lg:grid-cols-3 gap-6 animate-fade-in">
            {/* Left side theory columns */}
            <div className="lg:col-span-2 space-y-6">
              <section className="bg-slate-900/50 rounded-xl p-6 border border-slate-800">
                <h3 className="text-lg font-bold text-indigo-400 flex items-center gap-2 mb-3">
                  <span className="w-1.5 h-5 bg-indigo-500 rounded-full inline-block"></span>
                  {currentContent.theory.definitionTitle}
                </h3>
                <p className="text-slate-300 leading-relaxed text-sm md:text-base">
                  {currentContent.theory.definitionText}
                </p>
              </section>

              <section className="bg-slate-900/50 rounded-xl p-6 border border-slate-800">
                <h3 className="text-lg font-bold text-indigo-400 flex items-center gap-2 mb-3">
                  <span className="w-1.5 h-5 bg-indigo-500 rounded-full inline-block"></span>
                  {currentContent.theory.strengthTitle}
                </h3>
                <p className="text-slate-300 text-sm md:text-base mb-3">
                  {currentContent.theory.strengthDef}
                </p>
                <div className="bg-slate-950 rounded-lg p-4 my-4 flex justify-center items-center">
                  <MathFormula formula={currentContent.theory.strengthFormula} display={true} />
                </div>
                <div className="space-y-2 text-sm text-slate-300">
                  <p className="flex items-start gap-2">
                    <span className="text-emerald-400 font-bold">•</span>
                    <MathFormula formula={currentContent.theory.strengthUnit} />
                  </p>
                  <p className="flex items-start gap-2">
                    <span className="text-emerald-400 font-bold">•</span>
                    <span>{currentContent.theory.strengthDirection}</span>
                  </p>
                </div>
              </section>

              <section className="bg-slate-900/50 rounded-xl p-6 border border-slate-800">
                <h3 className="text-lg font-bold text-indigo-400 flex items-center gap-2 mb-3">
                  <span className="w-1.5 h-5 bg-indigo-500 rounded-full inline-block"></span>
                  {currentContent.theory.pointChargeTitle}
                </h3>
                <p className="text-slate-300 text-sm md:text-base mb-3">
                  {currentContent.theory.pointChargeText}
                </p>
                <div className="bg-slate-950 rounded-lg p-4 my-4 flex justify-center items-center">
                  <MathFormula formula={currentContent.theory.pointChargeFormula} display={true} />
                </div>
                <p className="text-xs text-slate-400 italic text-center">
                  <MathFormula formula={currentContent.theory.pointChargeConst} />
                </p>
              </section>

              <section className="bg-slate-900/50 rounded-xl p-6 border border-slate-800">
                <h3 className="text-lg font-bold text-indigo-400 flex items-center gap-2 mb-3">
                  <span className="w-1.5 h-5 bg-indigo-500 rounded-full inline-block"></span>
                  {currentContent.theory.uniformTitle}
                </h3>
                <p className="text-slate-300 text-sm md:text-base mb-3">
                  {currentContent.theory.uniformText}
                </p>
                <div className="bg-slate-950 rounded-lg p-4 my-4 flex justify-center items-center">
                  <MathFormula formula={currentContent.theory.uniformFormula} display={true} />
                </div>
                <ul className="space-y-2 mt-4 text-sm text-slate-300">
                  {currentContent.theory.uniformFeatures.map((feat, idx) => (
                    <li key={idx} className="flex items-start gap-2.5">
                      <span className="text-indigo-400 mt-1">✔</span>
                      <span>{feat}</span>
                    </li>
                  ))}
                </ul>
              </section>
            </div>

            {/* Right side syllabus guidelines and fast superposition formula cards */}
            <div className="space-y-6">
              <div className="bg-gradient-to-br from-indigo-950/40 to-slate-900 rounded-xl p-6 border border-indigo-500/20">
                <h4 className="text-sm font-semibold uppercase tracking-wider text-indigo-400 mb-3 flex items-center gap-2">
                  <Info className="w-4 h-4 text-indigo-400" />
                  HKDSE Syllabus Requirements
                </h4>
                <ul className="space-y-3 text-xs text-slate-300 leading-relaxed">
                  <li className="flex items-start gap-1.5">
                    <span className="text-indigo-500">•</span>
                    <span>State the concept of electric field as force per unit charge.</span>
                  </li>
                  <li className="flex items-start gap-1.5">
                    <span className="text-indigo-500">•</span>
                    <span>Sketch electric field patterns for simple configurations of point charges and parallel plates.</span>
                  </li>
                  <li className="flex items-start gap-1.5">
                    <span className="text-indigo-500">•</span>
                    <span>Use Coulomb's law relationships for numerical evaluations of E-fields.</span>
                  </li>
                  <li className="flex items-start gap-1.5">
                    <span className="text-indigo-500">•</span>
                    <span>Calculate path mechanics of a charged particle projected into a uniform electric field.</span>
                  </li>
                </ul>
              </div>

              <div className="bg-slate-900/50 rounded-xl p-6 border border-slate-800">
                <h4 className="text-md font-bold text-indigo-400 mb-3">
                  {currentContent.theory.superpositionTitle}
                </h4>
                <p className="text-xs text-slate-300 leading-relaxed mb-4">
                  {currentContent.theory.superpositionText}
                </p>
                <div className="bg-slate-950 rounded-lg p-3 text-center mb-2">
                  <MathFormula formula={"\\vec{E}_{\\text{net}} = \\vec{E}_1 + \\vec{E}_2 + \\vec{E}_3 + \\dots"} display={true} />
                </div>
                <div className="text-xs text-slate-400 bg-slate-950/40 p-3 rounded-lg border border-slate-800/80">
                  <span className="font-semibold text-emerald-400">Exam Note:</span> Remember that fields are vectors! You cannot just add their magnitudes up. You must resolve components along perpendicular axes ($E_x$ and $E_y$) before compiling the resultant field.
                </div>
              </div>

              <div className="bg-indigo-900/10 rounded-xl p-6 border border-indigo-500/30 text-center">
                <h4 className="text-sm font-bold text-slate-200 mb-2">Ready to visualize electric fields?</h4>
                <p className="text-xs text-slate-400 mb-4">Launch our real-time interactive field line vector tracer and play with charge configurations.</p>
                <button
                  onClick={() => setActiveTab('sim')}
                  className="inline-flex items-center gap-1.5 px-4 py-2 bg-indigo-600 hover:bg-indigo-500 rounded-lg text-xs font-bold transition-all shadow-md active:scale-95 text-white"
                >
                  Open Simulator <ArrowRight className="w-3.5 h-3.5" />
                </button>
              </div>
            </div>
          </div>
        )}

        {/* TAB 2: INTERACTIVE SIMULATION */}
        {activeTab === 'sim' && (
          <div className="grid grid-cols-1 lg:grid-cols-3 gap-6 animate-fade-in">
            {/* Canvas Main Viewport */}
            <div className="lg:col-span-2 flex flex-col gap-4">
              <div className="relative rounded-xl border-2 border-slate-850 overflow-hidden shadow-2xl bg-slate-950 select-none">
                {/* Floating charge tracker header inside canvas area */}
                <div className="absolute top-3 left-3 z-10 bg-slate-900/90 border border-slate-850 px-3 py-1.5 rounded-lg flex gap-4 text-xs">
                  {simMode === 'points' && (
                    <>
                      <span className="flex items-center gap-1.5">
                        <span className="w-2.5 h-2.5 bg-red-500 rounded-full"></span>
                        q₁ = {q1 > 0 ? `+${q1}` : q1}
                      </span>
                      <span className="flex items-center gap-1.5">
                        <span className="w-2.5 h-2.5 bg-blue-500 rounded-full"></span>
                        q₂ = {q2 > 0 ? `+${q2}` : q2}
                      </span>
                    </>
                  )}
                  {simMode === 'plates' && (
                    <span className="flex items-center gap-1.5">
                      <span className="w-2.5 h-2.5 bg-red-500 rounded-full"></span>
                      Plate Density = {q1 > 0 ? `+${q1}` : q1}
                    </span>
                  )}
                  {simMode === 'image' && (
                    <span className="flex items-center gap-1.5">
                      <span className="w-2.5 h-2.5 bg-red-500 rounded-full"></span>
                      q₁ = {q1 > 0 ? `+${q1}` : q1}
                    </span>
                  )}
                  {testCharge.active && (
                    <span className="flex items-center gap-1.5 animate-pulse text-emerald-400 font-semibold">
                      <span className="w-2 h-2 bg-emerald-500 rounded-full"></span>
                      Test Charge Active
                    </span>
                  )}
                </div>

                <canvas
                  ref={canvasRef}
                  width={600}
                  height={400}
                  className="w-full h-auto block bg-slate-900 cursor-crosshair"
                  onMouseDown={handleCanvasMouseDown}
                  onMouseMove={handleCanvasMouseMove}
                  onMouseUp={handleCanvasMouseUp}
                  onMouseLeave={handleCanvasMouseUp}
                  onTouchStart={handleCanvasTouchStart}
                  onTouchMove={handleCanvasTouchMove}
                  onTouchEnd={handleCanvasMouseUp}
                />

                <div className="bg-slate-900/95 border-t border-slate-800 p-3 flex flex-wrap gap-4 items-center justify-between text-xs text-slate-400">
                  <span>{currentContent.sim.instruction}</span>
                  <div className="flex gap-2">
                    <button
                      onClick={handleResetSim}
                      className="px-3 py-1.5 bg-slate-800 hover:bg-slate-700 rounded text-slate-200 border border-slate-700 flex items-center gap-1.5 transition-all font-semibold"
                    >
                      <RefreshCw className="w-3.5 h-3.5" />
                      {currentContent.common.reset}
                    </button>
                  </div>
                </div>
              </div>

              {/* Dynamic trajectory disclaimer alert */}
              {testCharge.active && (
                <div className="bg-emerald-950/20 border border-emerald-500/30 rounded-xl p-4 flex gap-3 text-xs text-emerald-300">
                  <Info className="w-4 h-4 flex-shrink-0 text-emerald-400 mt-0.5" />
                  <p>{currentContent.sim.trajectoryAlert}</p>
                </div>
              )}
            </div>

            {/* Simulation controls panel */}
            <div className="space-y-6">
              <div className="bg-slate-900/50 border border-slate-800 rounded-xl p-5 space-y-5">
                
                {/* SETUP SELECTION TABS */}
                <div className="space-y-2">
                  <h4 className="text-xs font-bold uppercase tracking-wider text-slate-400">
                    {currentContent.sim.modeSelect}
                  </h4>
                  <div className="flex flex-col gap-1.5">
                    <button
                      onClick={() => setSimMode('points')}
                      className={`text-left text-xs p-2.5 rounded-lg border transition-all font-semibold ${
                        simMode === 'points'
                          ? 'bg-indigo-600/20 border-indigo-500 text-indigo-300'
                          : 'bg-slate-950/40 border-slate-800 hover:bg-slate-800/50 text-slate-400'
                      }`}
                    >
                      {currentContent.sim.modePoints}
                    </button>
                    <button
                      onClick={() => setSimMode('plates')}
                      className={`text-left text-xs p-2.5 rounded-lg border transition-all font-semibold ${
                        simMode === 'plates'
                          ? 'bg-indigo-600/20 border-indigo-500 text-indigo-300'
                          : 'bg-slate-950/40 border-slate-800 hover:bg-slate-800/50 text-slate-400'
                      }`}
                    >
                      {currentContent.sim.modePlates}
                    </button>
                    <button
                      onClick={() => setSimMode('image')}
                      className={`text-left text-xs p-2.5 rounded-lg border transition-all font-semibold ${
                        simMode === 'image'
                          ? 'bg-indigo-600/20 border-indigo-500 text-indigo-300'
                          : 'bg-slate-950/40 border-slate-800 hover:bg-slate-800/50 text-slate-400'
                      }`}
                    >
                      {currentContent.sim.modeImage}
                    </button>
                  </div>
                </div>

                <h4 className="text-sm font-bold uppercase tracking-wider text-slate-300 flex items-center gap-2 border-b border-slate-850 pb-2">
                  <Activity className="w-4 h-4 text-indigo-400" />
                  {currentContent.sim.controls}
                </h4>

                {/* Slider for Charge 1 or Plate voltage based on current mode */}
                <div className="space-y-2">
                  <div className="flex justify-between text-xs font-semibold text-slate-300">
                    <span>
                      {simMode === 'plates' ? currentContent.sim.plateVoltage : currentContent.sim.charge1}
                    </span>
                    <span className={q1 > 0 ? "text-red-400" : q1 < 0 ? "text-blue-400" : "text-slate-400"}>
                      {q1 > 0 ? `+${q1}` : q1} units
                    </span>
                  </div>
                  <input
                    type="range"
                    min="-5"
                    max="5"
                    step="1"
                    value={q1}
                    onChange={(e) => setQ1(parseInt(e.target.value))}
                    className="w-full h-1.5 bg-slate-800 rounded-lg appearance-none cursor-pointer accent-indigo-500"
                  />
                </div>

                {/* Slider for Charge 2 (Points Mode only) */}
                {simMode === 'points' && (
                  <div className="space-y-2">
                    <div className="flex justify-between text-xs font-semibold text-slate-300">
                      <span>{currentContent.sim.charge2}</span>
                      <span className={q2 > 0 ? "text-red-400" : q2 < 0 ? "text-blue-400" : "text-slate-400"}>
                        {q2 > 0 ? `+${q2}` : q2} units
                      </span>
                    </div>
                    <input
                      type="range"
                      min="-5"
                      max="5"
                      step="1"
                      value={q2}
                      onChange={(e) => setQ2(parseInt(e.target.value))}
                      className="w-full h-1.5 bg-slate-800 rounded-lg appearance-none cursor-pointer accent-indigo-500"
                    />
                  </div>
                )}

                {/* Checkbox Visualizations toggles */}
                <div className="space-y-3 pt-2 border-t border-slate-800/60">
                  <label className="flex items-center gap-2.5 text-xs text-slate-300 cursor-pointer">
                    <input
                      type="checkbox"
                      checked={showLines}
                      onChange={(e) => setShowLines(e.target.checked)}
                      className="rounded bg-slate-800 border-slate-700 text-indigo-600 focus:ring-indigo-500"
                    />
                    {currentContent.sim.showLines}
                  </label>

                  <label className="flex items-center gap-2.5 text-xs text-slate-300 cursor-pointer">
                    <input
                      type="checkbox"
                      checked={showVectors}
                      onChange={(e) => setShowVectors(e.target.checked)}
                      className="rounded bg-slate-800 border-slate-700 text-indigo-600 focus:ring-indigo-500"
                    />
                    {currentContent.sim.showVectors}
                  </label>

                  <label className="flex items-center gap-2.5 text-xs text-slate-300 cursor-pointer">
                    <input
                      type="checkbox"
                      checked={showPotential}
                      onChange={(e) => setShowPotential(e.target.checked)}
                      className="rounded bg-slate-800 border-slate-700 text-indigo-600 focus:ring-indigo-500"
                    />
                    {currentContent.sim.showPotential}
                  </label>
                </div>
              </div>

              {/* Spawning laboratory section */}
              <div className="bg-slate-900/50 border border-slate-800 rounded-xl p-5 space-y-4">
                <h4 className="text-sm font-bold text-slate-300 flex items-center gap-2">
                  <PlusCircle className="w-4.5 h-4.5 text-emerald-400" />
                  {currentContent.sim.testChargeTitle}
                </h4>
                <p className="text-xs text-slate-400 leading-relaxed">
                  {currentContent.sim.testChargeDesc}
                </p>

                {/* CTA Spawners */}
                <div className="grid grid-cols-2 gap-2 pt-1">
                  <button
                    onClick={() => spawnTestChargeAt(simMode === 'plates' ? 300 : 80, 80, 1)}
                    className="flex justify-center items-center gap-1.5 py-2 px-3 bg-emerald-600 hover:bg-emerald-500 active:scale-95 text-white text-xs font-bold rounded-lg transition-all shadow-md"
                  >
                    <PlusCircle className="w-4 h-4" />
                    {currentContent.sim.spawnPos}
                  </button>
                  <button
                    onClick={() => spawnTestChargeAt(simMode === 'plates' ? 300 : 80, 80, -1)}
                    className="flex justify-center items-center gap-1.5 py-2 px-3 bg-purple-600 hover:bg-purple-500 active:scale-95 text-white text-xs font-bold rounded-lg transition-all shadow-md"
                  >
                    <MinusCircle className="w-4 h-4" />
                    {currentContent.sim.spawnNeg}
                  </button>
                </div>

                {/* Sub simulation flow utilities */}
                {testCharge.active && (
                  <div className="pt-3 border-t border-slate-800 flex justify-between items-center gap-2">
                    <button
                      onClick={() => setIsPlaying(!isPlaying)}
                      className="flex items-center gap-1 py-1.5 px-3 bg-slate-800 hover:bg-slate-700 rounded text-slate-300 text-xs font-semibold"
                    >
                      {isPlaying ? (
                        <>
                          <Pause className="w-3.5 h-3.5" />
                          {currentContent.common.pause}
                        </>
                      ) : (
                        <>
                          <Play className="w-3.5 h-3.5" />
                          {currentContent.common.play}
                        </>
                      )}
                    </button>
                    <button
                      onClick={() => setTestCharge(prev => ({ ...prev, active: false, trail: [] }))}
                      className="py-1.5 px-3 hover:bg-slate-800 rounded text-slate-400 text-xs"
                    >
                      {currentContent.common.clear}
                    </button>
                  </div>
                )}
              </div>
            </div>
          </div>
        )}

        {/* TAB 3: COMMON MISCONCEPTIONS */}
        {activeTab === 'misconception' && (
          <div className="space-y-6 max-w-4xl mx-auto animate-fade-in">
            {currentContent.misconceptions.map((item, idx) => (
              <div 
                key={idx} 
                className="bg-slate-900/40 border border-slate-800 rounded-xl overflow-hidden shadow-lg transition-all hover:border-slate-750"
              >
                {/* Header Flag / Myth Section */}
                <div className="p-5 border-b border-slate-800 bg-red-950/10 flex items-start gap-3.5">
                  <div className="p-2 bg-red-500/10 text-red-400 rounded-lg mt-0.5">
                    <AlertTriangle className="w-5 h-5" />
                  </div>
                  <div>
                    <span className="text-xs font-bold uppercase tracking-widest text-red-400">
                      Myth {idx + 1}
                    </span>
                    <h4 className="text-md md:text-lg font-bold text-red-200 mt-1 leading-snug">
                      "{item.myth}"
                    </h4>
                  </div>
                </div>

                {/* Solution / Correct Scientific Logic Section */}
                <div className="p-5 bg-slate-900/10 flex items-start gap-3.5">
                  <div className="p-2 bg-emerald-500/10 text-emerald-400 rounded-lg mt-0.5">
                    <CheckCircle className="w-5 h-5" />
                  </div>
                  <div className="space-y-3 flex-1">
                    <span className="text-xs font-bold uppercase tracking-widest text-emerald-400">
                      Scientific Reality
                    </span>
                    <p className="text-sm md:text-base text-slate-300 leading-relaxed">
                      {item.reality}
                    </p>

                    {/* Integrated dynamic simulation anchor */}
                    <button
                      onClick={() => handleTryInSim(idx)}
                      className="mt-2 inline-flex items-center gap-1.5 text-xs text-indigo-400 hover:text-indigo-300 font-semibold transition-colors focus:outline-none"
                    >
                      {item.actionLabel}
                      <ArrowRight className="w-3.5 h-3.5" />
                    </button>
                  </div>
                </div>
              </div>
            ))}
          </div>
        )}

        {/* TAB 4: EXAM PREP EXERCISES */}
        {activeTab === 'exercise' && (
          <div className="max-w-4xl mx-auto space-y-8 animate-fade-in">
            
            {/* Exercises HUD Scoreboard bar */}
            <div className="bg-slate-900 border border-slate-800 rounded-xl p-4 flex flex-col sm:flex-row justify-between items-center gap-3">
              <div>
                <h4 className="text-sm font-bold text-slate-300">HKDSE Standard Mastery Tracker</h4>
                <p className="text-xs text-slate-400">Answer all simulated exam level multi-choice questions below.</p>
              </div>
              <div className="flex items-center gap-4">
                <span className="text-xs text-slate-400">
                  {currentContent.common.score}: <strong className="text-indigo-400 text-lg">{totalCorrect}</strong> / 3
                </span>
                <div className="w-24 bg-slate-800 h-2 rounded-full overflow-hidden">
                  <div 
                    className="bg-indigo-500 h-full transition-all duration-300" 
                    style={{ width: `${(totalCorrect / 3) * 100}%` }}
                  />
                </div>
              </div>
            </div>

            {/* Loop through question keys */}
            {['q1', 'q2', 'q3'].map((qKey, qIdx) => {
              const qData = currentContent.exercise[qKey];
              const progress = exerciseProgress[qKey];
              const isSelected = progress.selected !== null;

              return (
                <div key={qKey} className="bg-slate-900/50 border border-slate-800 rounded-xl p-5 md:p-6 space-y-4 shadow-md">
                  {/* Title and Badge */}
                  <div className="flex items-center justify-between border-b border-slate-800 pb-3 gap-2">
                    <span className="px-2.5 py-1 bg-indigo-950/40 text-indigo-400 border border-indigo-500/20 rounded-full text-xs font-bold">
                      Question {qIdx + 1}
                    </span>
                    {progress.isChecked && (
                      <span className={`text-xs font-bold ${progress.selected === qData.answer ? "text-emerald-400" : "text-red-400"}`}>
                        {progress.selected === qData.answer ? currentContent.common.correct : currentContent.common.incorrect}
                      </span>
                    )}
                  </div>

                  {/* Question Prompt */}
                  <h4 className="text-md font-bold text-slate-200 leading-relaxed pt-1">
                    {qData.question}
                  </h4>

                  {/* Multiple Choice Options List */}
                  <div className="space-y-2.5 pt-1">
                    {qData.options.map((option, oIdx) => {
                      const isOptionSelected = progress.selected === oIdx;
                      let optionBg = "bg-slate-950/50 hover:bg-slate-800 border-slate-800";
                      
                      if (progress.isChecked) {
                        if (oIdx === qData.answer) {
                          // Correct option is always green
                          optionBg = "bg-emerald-950/20 border-emerald-500/50 text-emerald-300";
                        } else if (isOptionSelected) {
                          // Wrong chosen option is red
                          optionBg = "bg-red-950/20 border-red-500/50 text-red-300";
                        } else {
                          optionBg = "bg-slate-950/30 border-slate-850 opacity-50";
                        }
                      } else if (isOptionSelected) {
                        // Current selection highlight
                        optionBg = "bg-indigo-950/40 border-indigo-500/80 text-indigo-200";
                      }

                      return (
                        <button
                          key={oIdx}
                          disabled={progress.isChecked}
                          onClick={() => handleSelectOption(qKey, oIdx)}
                          className={`w-full text-left p-3.5 rounded-lg border text-sm transition-all flex justify-between items-center ${optionBg}`}
                        >
                          <span>{option}</span>
                          {isOptionSelected && !progress.isChecked && (
                            <span className="w-2 h-2 bg-indigo-400 rounded-full"></span>
                          )}
                        </button>
                      );
                    })}
                  </div>

                  {/* Action submission row */}
                  <div className="pt-2 flex flex-col sm:flex-row justify-between items-start sm:items-center gap-3">
                    {/* Trigger hints */}
                    {!progress.isChecked && (
                      <details className="text-xs text-slate-400 cursor-pointer select-none group">
                        <summary className="hover:text-slate-200 font-semibold list-none flex items-center gap-1 focus:outline-none">
                          <span>💡 {currentContent.common.hint}</span>
                        </summary>
                        <p className="mt-2 bg-slate-950/40 p-3 rounded border border-slate-800 text-slate-300 leading-relaxed max-w-xl">
                          {qData.hint}
                        </p>
                      </details>
                    )}

                    {/* Explanations displayed dynamically post submittal */}
                    {progress.isChecked && (
                      <div className="w-full bg-slate-950/40 border border-slate-800/80 rounded-lg p-4 space-y-2">
                        <span className="text-xs font-bold text-indigo-400 uppercase tracking-widest flex items-center gap-1.5">
                          <Info className="w-3.5 h-3.5" />
                          {currentContent.common.explanation}
                        </span>
                        <p className="text-xs text-slate-300 whitespace-pre-line leading-relaxed">
                          {qData.explanations}
                        </p>
                      </div>
                    )}

                    {/* Submit utility buttons */}
                    <div className="flex gap-2 self-end">
                      {progress.isChecked ? (
                        <button
                          onClick={() => handleResetExercise(qKey)}
                          className="px-4 py-2 bg-slate-800 hover:bg-slate-700 active:scale-95 text-xs text-slate-300 font-bold rounded-lg transition-all border border-slate-700"
                        >
                          Try Again
                        </button>
                      ) : (
                        <button
                          disabled={!isSelected}
                          onClick={() => handleCheckAnswer(qKey)}
                          className={`px-4 py-2 text-xs font-bold rounded-lg transition-all shadow ${
                            isSelected 
                              ? 'bg-indigo-600 hover:bg-indigo-500 active:scale-95 text-white' 
                              : 'bg-slate-800 text-slate-500 cursor-not-allowed border border-slate-850'
                          }`}
                        >
                          {currentContent.common.checkAnswer}
                        </button>
                      )}
                    </div>
                  </div>
                </div>
              );
            })}
          </div>
        )}

        {/* TAB 5: CONSOLIDATION */}
        {activeTab === 'consolidation' && (
          <div className="space-y-8 animate-fade-in">
            {/* Dynamic Comparison Matrix Section */}
            <div className="bg-slate-900/50 border border-slate-800 rounded-xl p-5 md:p-6 space-y-4">
              <h3 className="text-md md:text-lg font-bold text-indigo-400 flex items-center gap-2">
                <span className="w-1.5 h-5 bg-indigo-500 rounded-full inline-block"></span>
                {currentContent.consolidation.compareTitle}
              </h3>
              
              <div className="overflow-x-auto rounded-lg border border-slate-800 shadow-lg">
                <table className="w-full text-left text-xs md:text-sm text-slate-300">
                  <thead className="bg-slate-900 border-b border-slate-800 text-slate-200 font-bold">
                    <tr>
                      {currentContent.consolidation.cols.map((col, idx) => (
                        <th key={idx} className="p-4">{col}</th>
                      ))}
                    </tr>
                  </thead>
                  <tbody className="divide-y divide-slate-850 bg-slate-950/40">
                    {currentContent.consolidation.rows.map((row, rIdx) => (
                      <tr key={rIdx} className="hover:bg-slate-900/20 transition-colors">
                        <td className="p-4 font-semibold text-indigo-300">{row[0]}</td>
                        <td className="p-4 leading-relaxed">{row[1]}</td>
                        <td className="p-4 leading-relaxed">{row[2]}</td>
                      </tr>
                    ))}
                  </tbody>
                </table>
              </div>
            </div>

            {/* Revision Checklist cards */}
            <div className="grid grid-cols-1 md:grid-cols-3 gap-6">
              
              {/* Checklist checklist items tracker */}
              <div className="md:col-span-2 bg-slate-900/50 border border-slate-800 rounded-xl p-5 md:p-6 space-y-4">
                <h3 className="text-md md:text-lg font-bold text-indigo-400 flex items-center gap-2">
                  <span className="w-1.5 h-5 bg-indigo-500 rounded-full inline-block"></span>
                  {currentContent.consolidation.checklistTitle}
                </h3>
                <p className="text-xs text-slate-400">Check off items as you revise to monitor your syllabus coverage.</p>
                
                <div className="space-y-3 pt-2">
                  {currentContent.consolidation.checklistItems.map((item, index) => (
                    <label 
                      key={index}
                      className="flex items-start gap-3 p-3 bg-slate-950/50 border border-slate-850 rounded-lg hover:border-slate-750 transition-all cursor-pointer"
                    >
                      <input
                        type="checkbox"
                        checked={checkedItems[index]}
                        onChange={() => handleToggleChecklist(index)}
                        className="mt-1 rounded bg-slate-800 border-slate-700 text-indigo-600 focus:ring-indigo-500 w-4 h-4"
                      />
                      <span className={`text-xs md:text-sm leading-relaxed text-slate-300 ${checkedItems[index] ? 'line-through text-slate-500 decoration-slate-600' : ''}`}>
                        {item}
                      </span>
                    </label>
                  ))}
                </div>
              </div>

              {/* Constants cheat sheet card right */}
              <div className="space-y-6">
                <div className="bg-slate-900/50 border border-slate-800 rounded-xl p-5 space-y-4">
                  <h4 className="text-sm font-bold text-slate-200 border-b border-slate-800 pb-2">
                    🔑 HKDSE Constants Box
                  </h4>
                  <div className="space-y-3.5 text-xs text-slate-300">
                    <div>
                      <span className="block text-slate-500 font-semibold uppercase tracking-wider">Coulomb Constant (k)</span>
                      <MathFormula formula={"k = 9.0 \\times 10^9 \\text{ N m}^2 \\text{ C}^{-2}"} />
                    </div>
                    <div>
                      <span className="block text-slate-500 font-semibold uppercase tracking-wider">Permittivity of Free Space</span>
                      <MathFormula formula={"\\varepsilon_0 = 8.85 \\times 10^{-12} \\text{ F m}^{-1}"} />
                    </div>
                    <div>
                      <span className="block text-slate-500 font-semibold uppercase tracking-wider">Elementary Charge (e)</span>
                      <MathFormula formula={"e = 1.60 \\times 10^{-19} \\text{ C}"} />
                    </div>
                    <div>
                      <span className="block text-slate-500 font-semibold uppercase tracking-wider">Electron Mass (m_e)</span>
                      <MathFormula formula={"m_e = 9.11 \\times 10^{-31} \\text{ kg}"} />
                    </div>
                  </div>
                </div>

                <div className="bg-slate-900/50 border border-slate-800 rounded-xl p-5 space-y-2 text-xs">
                  <h4 className="text-sm font-bold text-slate-200 border-b border-slate-800 pb-2">
                    📝 DSE Formula Index
                  </h4>
                  <ul className="space-y-2 pt-1 text-slate-300">
                    <li className="flex justify-between border-b border-slate-850 pb-1.5">
                      <span>Field Strength Def:</span>
                      <strong className="text-indigo-400">E = F/q</strong>
                    </li>
                    <li className="flex justify-between border-b border-slate-850 pb-1.5">
                      <span>Point Charge Field:</span>
                      <strong className="text-indigo-400">E = kQ/r²</strong>
                    </li>
                    <li className="flex justify-between border-b border-slate-850 pb-1.5">
                      <span>Coulomb Force:</span>
                      <strong className="text-indigo-400">F = kQq/r²</strong>
                    </li>
                    <li className="flex justify-between">
                      <span>Parallel Plate Field:</span>
                      <strong className="text-indigo-400">E = V/d</strong>
                    </li>
                  </ul>
                </div>
              </div>

            </div>
          </div>
        )}

      </main>

      {/* ==========================================
          FOOTER COPYRIGHT INFO
          ========================================== */}
      <footer className="border-t border-slate-850 bg-slate-950 py-6 px-4 mt-12 text-center text-xs text-slate-500">
        <div className="max-w-6xl mx-auto flex flex-col md:flex-row justify-between items-center gap-3">
          <p>© 2026 HKDSE Physics Educator Toolkit. Perfect for Form 4, 5 and 6 learning.</p>
          <p className="text-slate-600">Built using React, TailwindCSS, & HTML5 Canvas vector field solvers.</p>
        </div>
      </footer>

    </div>
  );
}
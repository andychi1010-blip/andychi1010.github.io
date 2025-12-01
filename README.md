import React, { useState, useEffect, useRef } from 'react';
import { 
  MapPin, 
  Calendar, 
  Coffee, 
  Utensils, 
  Sun, 
  Car, 
  Navigation, 
  CheckCircle2, 
  Circle,
  CreditCard,
  Trash2,
  Plane,
  Waves,
  ShoppingBag,
  PlaneTakeoff,
  PlaneLanding,
  Hotel,
  FileText,
  Sparkles,
  Loader2,
  ListChecks,
  X,
  ChevronDown,
  ChevronRight,
  Clock
} from 'lucide-react';

// --- Gemini API 配置與工具函數 ---

const API_URL = "https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash-preview-09-2025:generateContent";
const API_KEY = ""; // Canvas環境會自動提供

const fetchWithRetry = async (payload, retries = 3) => {
  for (let i = 0; i < retries; i++) {
    try {
      const response = await fetch(`${API_URL}?key=${API_KEY}`, {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify(payload)
      });
      if (!response.ok) throw new Error(`HTTP error! status: ${response.status}`);
      
      const result = await response.json();
      const text = result.candidates?.[0]?.content?.parts?.[0]?.text || '未能生成內容，請再試一次。';
      return text;
    } catch (error) {
      console.error(`Attempt ${i + 1} failed:`, error);
      if (i === retries - 1) throw new Error("API calls failed after multiple retries.");
      await new Promise(resolve => setTimeout(resolve, Math.pow(2, i) * 1000));
    }
  }
};

// --- 數據設定 ---

const flightData = {
  outbound: { 
    airline: "樂桃航空 Peach", 
    code: "MM926", 
    date: "2025/12/09 (二)",
    time: "15:20 - 17:50", 
    from: "TPE 桃園 T1", 
    to: "OKA 那霸 I" 
  },
  inbound: { 
    airline: "台灣虎航 Tigerair", 
    code: "IT231", 
    date: "2025/12/17 (三)",
    time: "09:45 - 10:20", 
    from: "OKA 那霸 I", 
    to: "TPE 桃園 T1" 
  }
};

const hotelData = [
  { 
    id: 1,
    name: "沖繩喜璃癒志LCH海灘度假村", 
    engName: "OKINAWA KARIYUSHI LCH.RESORT on The Beach",
    days: "12/09 - 12/12 (3晚)", 
    area: "名護市 (北部)",
    address: "沖縄県名護市喜瀬115-2", 
    phone: "0980-53-7000", 
    note: "Check-in: 15:00 | 入住 Day 1-4，位於北部海灘旁" 
  },
  { 
    id: 2,
    name: "松山新常飯店", 
    engName: "New Normal Hotel in MATSUYAMA",
    days: "12/12 - 12/17 (5晚)", 
    area: "那霸市 (松山)",
    address: "沖縄県那覇市松山1-35-14", 
    phone: "+81 98-894-4704", 
    note: "Check-in: 15:00 | 入住 Day 4-9，近單軌美榮橋站/縣廳前站" 
  }
];

const itineraryData = [
  {
    day: 1,
    area: "那霸市區",
    title: "初見那霸・國際通之夜",
    description: "抵達、城市漫步",
    activities: [
      { id: 'd1-1', time: "交通", text: "抵達那霸機場 (單軌電車/步行)", type: "transport" },
      { id: 'd1-2', time: "住宿", text: "飯店 Check-in", type: "hotel" },
      { id: 'd1-3', time: "活動", text: "國際通散策", type: "sightseeing" },
      { id: 'd1-4', time: "午餐", text: "國際通小吃 (Taco rice、沖繩麵)", type: "food" },
      { id: 'd1-5', time: "晚餐", text: "暖暮拉麵 或 うらら居酒屋", type: "food" },
    ]
  },
  {
    day: 2,
    area: "北部",
    title: "北部叢林冒險 (包車日)",
    description: "全新主題樂園、自然探險",
    activities: [
      { id: 'd2-1', time: "交通", text: "飯店出發 (全日包車)", type: "car" },
      { id: 'd2-2', time: "活動", text: "Junglia Jungle 主題樂園 (全日遊玩)", type: "activity" },
      { id: 'd2-3', time: "午餐", text: "樂園內餐廳 (多達15家選擇)", type: "food" },
      { id: 'd2-4', time: "晚餐", text: "北部/中北部山區餐廳 (請司機推薦私房森林餐廳)", type: "food" },
    ]
  },
  {
    day: 3,
    area: "中部",
    title: "中部親子時光 (包車日)",
    description: "動物互動、親子同樂",
    activities: [
      { id: 'd3-1', time: "交通", text: "飯店出發 (全日包車)", type: "car" },
      { id: 'd3-2', time: "活動", text: "沖繩兒童王國 (Zoo & Museum)", type: "activity" },
      { id: 'd3-3', time: "午餐", text: "兒童王國內 Welcome 飲食店 (輕食/飯糰)", type: "food" },
      { id: 'd3-4', time: "晚餐", text: "中部或那霸回程：親子餐廳 / 沖繩家常料理", type: "food" },
    ]
  },
  {
    day: 4,
    area: "那霸 (首里)",
    title: "首里古都・歷史漫步",
    description: "琉球王國歷史、古道",
    activities: [
      { id: 'd4-1', time: "交通", text: "前往首里 (單軌首里站 + 步行)", type: "transport" },
      { id: 'd4-2', time: "活動", text: "首里城公園巡禮", type: "sightseeing" },
      { id: 'd4-3', time: "午餐", text: "首里そば (或首里城周邊小餐館)", type: "food" },
      { id: 'd4-4', time: "活動", text: "金城町石疊道散步", type: "sightseeing" },
      { id: 'd4-5', time: "晚餐", text: "國際通附近 居酒屋 / 沖繩料理", type: "food" },
    ]
  },
  {
    day: 5,
    area: "那霸 (新都心)",
    title: "那霸城市文化行",
    description: "藝術、博物館、在地生活",
    activities: [
      { id: 'd5-1', time: "交通", text: "前往新都心 (單軌おもろまち站/美榮橋站)", type: "transport" },
      { id: 'd5-2', time: "活動", text: "沖繩縣立博物館・美術館", type: "sightseeing" },
      { id: 'd5-3', time: "午餐", text: "單軌站周邊時尚咖啡廳 / 市場小吃", type: "food" },
      { id: 'd5-4', time: "活動", text: "美榮橋站周邊探索", type: "sightseeing" },
      { id: 'd5-5', time: "晚餐", text: "花笠食堂 (體驗在地溫馨家常菜)", type: "food" },
    ]
  },
  {
    day: 6,
    area: "南部 (瀨長島)",
    title: "瀨長島・海景與溫泉",
    description: "絕景療癒、看飛機起降",
    activities: [
      { id: 'd6-1', time: "交通", text: "前往瀨長島 (計程車 或 接駁車)", type: "transport" },
      { id: 'd6-2', time: "活動", text: "瀨長島 Umikaji Terrace", type: "sightseeing" },
      { id: 'd6-3', time: "午餐", text: "瀨長島海景餐廳 / 咖啡廳", type: "food" },
      { id: 'd6-4', time: "活動", text: "龍神之湯 (泡湯賞海景)", type: "activity" },
      { id: 'd6-5', time: "晚餐", text: "幸せのパンケーキ (幸福鬆餅)", type: "food" },
    ]
  },
  {
    day: 7,
    area: "那霸 (新都心)",
    title: "新都心購物・牛排饗宴",
    description: "都市購物、免稅店、美食",
    activities: [
      { id: 'd7-1', time: "交通", text: "前往新都心商圈 (單軌おもろまち站)", type: "transport" },
      { id: 'd7-2', time: "活動", text: "DFS免稅店 / Main Place購物中心", type: "shopping" },
      { id: 'd7-3', time: "午餐", text: "新都心百貨公司美食街 / 餐廳", type: "food" },
      { id: 'd7-4', time: "晚餐", text: "ステーキ88 (Steak 88) 或附近和牛餐廳", type: "food" },
    ]
  },
  {
    day: 8,
    area: "那霸",
    title: "最後衝刺・市場與傳統味",
    description: "伴手禮採買、在地市場、百年古民家",
    activities: [
      { id: 'd8-1', time: "活動", text: "國際通最後採買", type: "shopping" },
      { id: 'd8-2', time: "活動", text: "牧志公設市場 & 平和通小吃街", type: "sightseeing" },
      { id: 'd8-3', time: "午餐", text: "牧志市場 海鮮丼 / 沖繩定食", type: "food" },
      { id: 'd8-4', time: "晚餐", text: "大家うふやー (百年古民家阿古豬)", type: "food" },
    ]
  },
  {
    day: 9,
    area: "那霸機場",
    title: "滿載而歸",
    description: "收拾心情、機場最後一餐",
    activities: [
      { id: 'd9-1', time: "交通", text: "飯店退房 & 前往那霸機場", type: "transport" },
      { id: 'd9-2', time: "活動", text: "逛機場商店", type: "shopping" },
      { id: 'd9-3', time: "午餐", text: "機場食堂 (空港食堂) 最後沖繩味", type: "food" },
      { id: 'd9-4', time: "交通", text: "回程 (溫暖的家)", type: "transport" },
    ]
  },
];

// --- 輔助組件 ---

const ActivityDetailModal = ({ activityName, onClose }) => {
  const [content, setContent] = useState('');
  const [isLoading, setIsLoading] = useState(false);

  useEffect(() => {
    const generateDetails = async () => {
      setIsLoading(true);
      setContent('');
      const systemPrompt = "請用繁體中文，擔任沖繩旅遊達人。針對地點提供一個 500 字以內、充滿魅力的介紹、必看重點和一個有趣的小知識。請使用 Markdown 格式化輸出。";
      const userQuery = `請為沖繩的旅遊活動或地點「${activityName}」提供詳細介紹。`;

      const payload = {
        contents: [{ parts: [{ text: userQuery }] }],
        tools: [{ "google_search": {} }],
        systemInstruction: { parts: [{ text: systemPrompt }] },
      };

      try {
        const resultText = await fetchWithRetry(payload);
        setContent(resultText);
      } catch (error) {
        setContent("AI 助手忙碌中，請稍後再試。");
      } finally {
        setIsLoading(false);
      }
    };

    generateDetails();
  }, [activityName]);

  const formatMarkdown = (text) => {
    if (!text) return null;
    let html = text.replace(/\*\*(.*?)\*\*/g, '<strong>$1</strong>');
    html = html.replace(/\n\n/g, '<p class="mt-3 mb-3"></p>');
    html = html.replace(/\n\*\s/g, '<ul class="list-disc ml-5 space-y-1 my-2"><li>').replace(/(\n[^\*])/g, '</li>$1');
    html = html.replace(/#+\s(.*?)\n/g, '<h3>$1</h3>');
    return <div dangerouslySetInnerHTML={{ __html: html }} />;
  };

  return (
    <div className="fixed inset-0 bg-gray-900 bg-opacity-75 flex items-center justify-center p-4 z-50">
      <div className="bg-white rounded-xl shadow-2xl max-w-lg w-full max-h-[90vh] overflow-y-auto transform transition-all p-5">
        <div className="flex justify-between items-start mb-4 border-b pb-3">
          <h2 className="text-xl font-bold text-gray-800 flex items-center gap-2">
            <Sparkles size={20} className="text-pink-500"/> {activityName} 詳情
          </h2>
          <button onClick={onClose} className="text-gray-400 hover:text-gray-600">
            <X size={24} />
          </button>
        </div>
        
        {isLoading ? (
          <div className="flex flex-col items-center justify-center py-10 text-blue-500">
            <Loader2 size={32} className="animate-spin mb-3" />
            <p className="text-sm">AI 助手正在查詢沖繩資料庫...</p>
          </div>
        ) : (
          <div className="prose text-sm text-gray-700 leading-relaxed">
            {formatMarkdown(content)}
          </div>
        )}
      </div>
    </div>
  );
};

const ActivityItem = ({ item, completed, onToggle, onDetailClick }) => {
  const getIcon = (type) => {
    switch(type) {
      case 'food': return <Utensils className="text-orange-500" size={16} />;
      case 'transport': return <Car className="text-blue-500" size={16} />;
      case 'shopping': return <ShoppingBag className="text-pink-500" size={16} />;
      case 'coffee': return <Coffee className="text-purple-500" size={16} />;
      case 'activity': return <Waves className="text-cyan-500" size={16} />;
      case 'hotel': return <Hotel className="text-indigo-500" size={16} />;
      default: return <MapPin className="text-green-500" size={16} />;
    }
  };

  return (
    <div 
      className={`flex items-start p-3 mb-2 rounded-lg border transition-all ${completed ? 'bg-gray-50 border-gray-200 opacity-60' : 'bg-white border-gray-100 shadow-sm'}`}
    >
      <div className="mt-1 mr-3 text-gray-400 cursor-pointer" onClick={onToggle}>
        {completed ? <CheckCircle2 className="text-green-500" size={20} /> : <Circle size={20} />}
      </div>
      
      <div className="flex-1">
        <div className="flex items-center text-xs font-semibold text-gray-500 mb-1">
          <span className="bg-gray-100 px-2 py-0.5 rounded mr-2 text-gray-600">{item.time}</span>
          {getIcon(item.type)}
        </div>
        <h4 className={`text-sm font-medium ${completed ? 'line-through text-gray-400' : 'text-gray-800'}`}>
          {item.text}
        </h4>
      </div>

      <button 
        onClick={() => onDetailClick(item.text)}
        className="ml-3 p-1.5 bg-pink-100 text-pink-500 rounded-full hover:bg-pink-200 transition-colors shrink-0 shadow-sm active:scale-95"
        title="AI 詳情"
      >
        <Sparkles size={16} />
      </button>
    </div>
  );
};

// 新增：單日顯示卡片（無手風琴效果，直接顯示內容）
const SingleDayView = ({ dayData, completedActivities, toggleActivity, onActivityDetail }) => {
  const totalActs = dayData.activities.length;
  const doneActs = dayData.activities.filter(a => completedActivities.includes(a.id)).length;
  const progress = Math.round((doneActs / totalActs) * 100);

  return (
    <div className="bg-white rounded-xl shadow-sm border border-gray-100 overflow-hidden min-h-[50vh]">
      <div className="p-5 bg-gradient-to-br from-blue-50 to-white border-b border-gray-100">
        <div className="flex justify-between items-start mb-2">
            <div>
              <span className="text-xs font-bold text-blue-600 tracking-wider bg-blue-100 px-2 py-0.5 rounded">
                DAY {dayData.day}
              </span>
              <h3 className="text-xl font-bold text-gray-800 mt-2">{dayData.title}</h3>
            </div>
            <span className="text-xs text-gray-500 font-medium bg-gray-50 px-2 py-1 rounded border border-gray-200">
                {dayData.area}
            </span>
        </div>
        <p className="text-sm text-gray-500 mb-4">{dayData.description}</p>
        
        <div className="flex items-center gap-2">
          <div className="flex-1 h-1.5 bg-gray-200 rounded-full overflow-hidden">
            <div 
              className="h-full bg-blue-500 rounded-full transition-all duration-500" 
              style={{ width: `${progress}%` }}
            ></div>
          </div>
          <span className="text-xs text-gray-400 font-mono">{doneActs}/{totalActs}</span>
        </div>
      </div>

      <div className="p-4 bg-gray-50/50">
        {dayData.activities.map(act => (
          <ActivityItem 
            key={act.id} 
            item={act} 
            completed={completedActivities.includes(act.id)}
            onToggle={() => toggleActivity(act.id)}
            onDetailClick={onActivityDetail}
          />
        ))}
      </div>
    </div>
  );
};

const BudgetTracker = () => {
  const [items, setItems] = useState([]);
  const [desc, setDesc] = useState("");
  const [amount, setAmount] = useState("");
  const [rate, setRate] = useState(0.22);

  const addExpense = () => {
    if (!desc || !amount) return;
    const newItem = {
      id: Date.now(),
      desc,
      amount: parseFloat(amount),
    };
    setItems([newItem, ...items]);
    setDesc("");
    setAmount("");
  };

  const removeExpense = (id) => {
    setItems(items.filter(i => i.id !== id));
  };

  const totalYen = items.reduce((acc, cur) => acc + cur.amount, 0);
  const totalTwd = Math.round(totalYen * rate);

  return (
    <div className="bg-white p-4 rounded-xl shadow-md animate-in fade-in zoom-in duration-300">
      <h3 className="text-lg font-bold text-gray-800 mb-4 flex items-center gap-2">
        <CreditCard size={20} className="text-blue-500"/> 消費記帳
      </h3>
      
      <div className="bg-blue-50 p-4 rounded-lg mb-4 flex justify-between items-center">
        <div>
          <p className="text-xs text-blue-600 mb-1">總支出 (日幣)</p>
          <p className="text-2xl font-bold text-blue-800">¥{totalYen.toLocaleString()}</p>
        </div>
        <div className="text-right">
          <p className="text-xs text-gray-500 mb-1">約合台幣 (匯率 {rate})</p>
          <p className="text-xl font-bold text-gray-600">NT${totalTwd.toLocaleString()}</p>
        </div>
      </div>

      <div className="flex gap-2 mb-4">
        <input 
          type="text" 
          placeholder="項目" 
          className="flex-1 p-2 border border-gray-300 rounded-lg text-sm focus:outline-none focus:border-blue-500"
          value={desc}
          onChange={(e) => setDesc(e.target.value)}
        />
        <input 
          type="number" 
          placeholder="¥" 
          className="w-20 p-2 border border-gray-300 rounded-lg text-sm focus:outline-none focus:border-blue-500"
          value={amount}
          onChange={(e) => setAmount(e.target.value)}
        />
        <button 
          onClick={addExpense}
          className="bg-blue-500 text-white px-4 py-2 rounded-lg font-bold text-sm hover:bg-blue-600 active:scale-95 transition-transform"
        >
          記
        </button>
      </div>

      <div className="max-h-[50vh] overflow-y-auto">
        {items.length === 0 ? (
          <p className="text-center text-gray-400 py-4 text-sm">還沒有消費紀錄</p>
        ) : (
          items.map(item => (
            <div key={item.id} className="flex justify-between items-center border-b border-gray-100 py-2 last:border-0">
              <span className="text-sm text-gray-700">{item.desc}</span>
              <div className="flex items-center gap-3">
                <span className="text-sm font-mono font-medium">¥{item.amount}</span>
                <button onClick={() => removeExpense(item.id)} className="text-gray-400 hover:text-red-500">
                  <Trash2 size={14} />
                </button>
              </div>
            </div>
          ))
        )}
      </div>
    </div>
  );
};

const FlightsView = () => {
  const FlightCard = ({ title, data, icon: Icon, colorClass }) => (
    <div className="bg-white p-5 rounded-xl shadow-md border border-gray-100 mb-4 relative overflow-hidden group">
      <div className={`absolute right-0 top-0 p-4 opacity-5 group-hover:opacity-10 transition-opacity ${colorClass}`}>
        <Icon size={120} />
      </div>
      <div className="relative z-10">
        <div className="flex justify-between items-start mb-4">
            <div className="flex items-center gap-2">
                <div className={`p-2 rounded-lg ${colorClass} bg-opacity-10`}>
                    <Icon size={24} className={colorClass.replace('text', 'text')}/>
                </div>
                <div>
                    <span className="text-xs font-bold text-gray-400 uppercase tracking-wide">{title}</span>
                    <h4 className="text-xl font-bold text-gray-800">{data.airline}</h4>
                </div>
            </div>
            <span className="text-sm font-mono font-bold bg-gray-100 px-2 py-1 rounded text-gray-600">{data.code}</span>
        </div>

        <div className="flex justify-between items-center mb-4">
            <div className="text-center">
                <p className="text-2xl font-bold text-gray-800">{data.time.split(' - ')[0]}</p>
                <p className="text-xs text-gray-500 font-medium bg-gray-100 rounded px-1 mt-1">{data.from}</p>
            </div>
            <div className="flex flex-col items-center px-4 w-full">
                <p className="text-xs text-gray-400 mb-1">{data.date}</p>
                <div className="w-full h-0.5 bg-gray-200 relative flex items-center justify-center">
                    <Plane size={14} className="text-gray-400 rotate-90 absolute"/>
                </div>
            </div>
            <div className="text-center">
                <p className="text-2xl font-bold text-gray-800">{data.time.split(' - ')[1]}</p>
                <p className="text-xs text-gray-500 font-medium bg-gray-100 rounded px-1 mt-1">{data.to}</p>
            </div>
        </div>
      </div>
    </div>
  );

  return (
    <div className="animate-in fade-in slide-in-from-right-4 duration-300">
      <h2 className="text-xl font-bold text-gray-800 mb-4 px-1">我的航班</h2>
      <FlightCard title="OUTBOUND 去程" data={flightData.outbound} icon={PlaneTakeoff} colorClass="text-pink-500" />
      <FlightCard title="INBOUND 回程" data={flightData.inbound} icon={PlaneLanding} colorClass="text-orange-500" />
      
      <div className="bg-blue-50 p-4 rounded-xl border border-blue-100 mt-6">
        <h3 className="font-bold text-blue-800 mb-2 text-sm flex items-center gap-2">
            <Sparkles size={16}/> 行李小提醒
        </h3>
        <ul className="text-xs text-blue-700 space-y-1.5 list-disc list-inside">
            <li>樂桃/虎航 手提行李通常限重 7-10kg (2件)。</li>
            <li>行動電源、鋰電池請務必隨身攜帶，不可託運。</li>
            <li>液體超過 100ml 必須託運。</li>
        </ul>
      </div>
    </div>
  );
};

const HotelsView = () => {
  return (
    <div className="animate-in fade-in slide-in-from-right-4 duration-300 space-y-4">
      <h2 className="text-xl font-bold text-gray-800 mb-2 px-1">住宿安排</h2>
      {hotelData.map((hotel, index) => (
        <div key={hotel.id} className="bg-white rounded-xl shadow-md border border-gray-100 overflow-hidden">
            <div className={`h-2 w-full ${index === 0 ? 'bg-indigo-500' : 'bg-teal-500'}`}></div>
            <div className="p-5">
                <div className="flex justify-between items-start mb-2">
                    <div>
                        <span className={`text-[10px] font-bold px-2 py-0.5 rounded text-white mb-2 inline-block ${index === 0 ? 'bg-indigo-500' : 'bg-teal-500'}`}>
                            {index === 0 ? 'PART 1' : 'PART 2'}
                        </span>
                        <h3 className="text-lg font-bold text-gray-800 leading-tight">{hotel.name}</h3>
                        <p className="text-xs text-gray-500 mt-1">{hotel.engName}</p>
                    </div>
                </div>
                
                <div className="space-y-3 mt-4">
                    <div className="flex items-center gap-3 text-sm text-gray-700">
                        <Calendar size={18} className="text-gray-400"/>
                        <span className="font-medium bg-gray-50 px-2 py-1 rounded">{hotel.days}</span>
                    </div>
                    <div className="flex items-start gap-3 text-sm text-gray-700">
                        <MapPin size={18} className="text-gray-400 mt-0.5"/>
                        <span>{hotel.address}</span>
                    </div>
                    <div className="flex items-center gap-3 text-sm text-gray-700">
                        <Navigation size={18} className="text-gray-400"/>
                        <span>{hotel.area}</span>
                    </div>
                </div>

                <div className="mt-4 pt-4 border-t border-gray-50">
                    <p className="text-xs text-gray-500 flex items-start gap-1.5">
                        <span className="bg-yellow-100 text-yellow-700 px-1.5 rounded font-bold">Note</span>
                        {hotel.note}
                    </p>
                </div>
            </div>
        </div>
      ))}
    </div>
  );
};

// --- 主應用程式組件 ---

export default function OkinawaTripApp() {
  const [activeTab, setActiveTab] = useState('itinerary');
  const [selectedDay, setSelectedDay] = useState(1); // 控制行程 Tab 的天數選擇
  const [completedActivities, setCompletedActivities] = useState([]);
  const [showWelcome, setShowWelcome] = useState(true);
  const [activeActivityDetail, setActiveActivityDetail] = useState(null);
  const [tripStatus, setTripStatus] = useState({ text: '', isPre: true });
  
  // Ref 用於捲動
  const daysScrollRef = useRef(null);

  // LocalStorage 持久化
  useEffect(() => {
    const saved = localStorage.getItem('okinawa_completed');
    if (saved) setCompletedActivities(JSON.parse(saved));
    const timer = setTimeout(() => setShowWelcome(false), 3000);
    return () => clearTimeout(timer);
  }, []);

  useEffect(() => {
    localStorage.setItem('okinawa_completed', JSON.stringify(completedActivities));
  }, [completedActivities]);

  // 計算倒數日或旅程天數
  useEffect(() => {
    const calculateStatus = () => {
        const now = new Date();
        const start = new Date('2025-12-09T00:00:00');
        const end = new Date('2025-12-17T23:59:59');
        
        // 重設時間部分以精確比較天數
        const todayZero = new Date(now.getFullYear(), now.getMonth(), now.getDate());
        const startZero = new Date(start.getFullYear(), start.getMonth(), start.getDate());

        if (todayZero < startZero) {
            const diffTime = Math.abs(startZero - todayZero);
            const diffDays = Math.ceil(diffTime / (1000 * 60 * 60 * 24)); 
            setTripStatus({ text: `倒數 ${diffDays} 天`, isPre: true });
        } else if (now >= start && now <= end) {
             const diffTime = Math.abs(now - start);
             const diffDays = Math.floor(diffTime / (1000 * 60 * 60 * 24)) + 1;
             setTripStatus({ text: `Day ${diffDays}`, isPre: false });
        } else if (now > end) {
             setTripStatus({ text: "旅程結束", isPre: false });
        } else {
             // 當天剛好是開始日
             setTripStatus({ text: "Day 1", isPre: false });
        }
    };
    
    calculateStatus();
    const timer = setInterval(calculateStatus, 60000); // 每分鐘更新
    return () => clearInterval(timer);
  }, []);

  const toggleActivity = (id) => {
    if (completedActivities.includes(id)) {
      setCompletedActivities(prev => prev.filter(item => item !== id));
    } else {
      setCompletedActivities(prev => [...prev, id]);
    }
  };

  const handleActivityDetail = (activityText) => {
    setActiveActivityDetail(activityText);
  };

  const handleDayClick = (day) => {
    setSelectedDay(day);
  };

  return (
    <div className="min-h-screen bg-gray-50 font-sans text-gray-900 pb-24">
      
      {/* Header */}
      <header className="bg-gradient-to-r from-blue-500 to-cyan-500 text-white p-4 sticky top-0 z-20 shadow-md">
        <div className="flex justify-between items-center max-w-md mx-auto">
          <div>
            <h1 className="text-xl font-bold flex items-center gap-2">
              <Plane size={24} className="animate-pulse" /> 2025 沖繩行
            </h1>
            <p className="text-blue-100 text-xs mt-0.5 tracking-wide">9 Days Trip • Dec 9-17</p>
          </div>
          <div className={`px-3 py-1 rounded-full text-xs font-medium backdrop-blur-sm border border-white/30 flex items-center gap-1 ${tripStatus.isPre ? 'bg-orange-400/80 text-white' : 'bg-white/20'}`}>
            {tripStatus.isPre && <Clock size={12} />}
            {tripStatus.text}
          </div>
        </div>
      </header>

      {/* Main Content Area */}
      <main className="p-4 max-w-md mx-auto pt-4">
        
        {activeTab === 'itinerary' && (
          <div className="animate-in fade-in slide-in-from-bottom-4 duration-500">
            
            {/* 行程概覽圖片 (Day 1 - 9 上方) */}
            <div className="mb-4 rounded-xl overflow-hidden shadow-sm border border-gray-100">
               {/* 提示：如果您想使用自己上傳的圖片 S__211476484.jpg，
                  請將下方的 src 替換為該圖片的公開連結或 Base64 編碼。
                  此處目前使用 Unsplash 的沖繩圖片作為示意。
               */}
               <img 
                 src="https://images.unsplash.com/photo-1542051841857-5f90071e7989?q=80&w=3270&auto=format&fit=crop" 
                 alt="沖繩行程概覽" 
                 className="w-full h-40 object-cover"
               />
               <div className="bg-white p-2 text-center text-xs text-gray-500">
                 ✨ 9天8夜 完美放鬆之旅
               </div>
            </div>

            {/* Horizontal Day Selector */}
            <div className="mb-4 -mx-4 px-4 overflow-x-auto no-scrollbar" ref={daysScrollRef}>
              <div className="flex space-x-2 pb-2 min-w-max">
                {itineraryData.map((day) => (
                  <button
                    key={day.day}
                    onClick={() => handleDayClick(day.day)}
                    className={`
                      flex flex-col items-center justify-center w-16 h-16 rounded-xl transition-all duration-200 border
                      ${selectedDay === day.day 
                        ? 'bg-blue-600 text-white border-blue-600 shadow-lg scale-105' 
                        : 'bg-white text-gray-500 border-gray-100 shadow-sm hover:bg-gray-50'
                      }
                    `}
                  >
                    <span className="text-[10px] opacity-80 font-medium">DAY</span>
                    <span className="text-xl font-bold leading-none">{day.day}</span>
                  </button>
                ))}
              </div>
            </div>

            {/* Display Selected Day Content */}
            {itineraryData.map(day => (
               day.day === selectedDay && (
                <div key={day.day} className="animate-in fade-in zoom-in duration-300">
                    <SingleDayView
                        dayData={day}
                        completedActivities={completedActivities}
                        toggleActivity={toggleActivity}
                        onActivityDetail={handleActivityDetail}
                    />
                </div>
               )
            ))}

            <div className="h-8"></div>
          </div>
        )}

        {activeTab === 'flights' && <FlightsView />}
        {activeTab === 'hotels' && <HotelsView />}
        {activeTab === 'budget' && <BudgetTracker />}

      </main>

      {/* Activity Detail Modal */}
      {activeActivityDetail && (
        <ActivityDetailModal 
          activityName={activeActivityDetail} 
          onClose={() => setActiveActivityDetail(null)} 
        />
      )}

      {/* Bottom Navigation */}
      <nav className="fixed bottom-0 left-0 right-0 bg-white border-t border-gray-200 pb-safe shadow-[0_-4px_10px_-1px_rgba(0,0,0,0.05)] z-30">
        <div className="flex justify-between items-center px-6 py-3 max-w-md mx-auto">
          <button 
            onClick={() => setActiveTab('itinerary')}
            className={`flex flex-col items-center gap-1 w-16 transition-colors ${activeTab === 'itinerary' ? 'text-blue-600' : 'text-gray-400 hover:text-gray-600'}`}
          >
            <Calendar size={24} strokeWidth={activeTab === 'itinerary' ? 2.5 : 2} />
            <span className="text-[10px] font-medium">行程</span>
          </button>

          <button 
            onClick={() => setActiveTab('flights')}
            className={`flex flex-col items-center gap-1 w-16 transition-colors ${activeTab === 'flights' ? 'text-blue-600' : 'text-gray-400 hover:text-gray-600'}`}
          >
            <Plane size={24} strokeWidth={activeTab === 'flights' ? 2.5 : 2} className="rotate-[-45deg]"/>
            <span className="text-[10px] font-medium">航班</span>
          </button>
          
          <button 
            onClick={() => setActiveTab('hotels')}
            className={`flex flex-col items-center gap-1 w-16 transition-colors ${activeTab === 'hotels' ? 'text-blue-600' : 'text-gray-400 hover:text-gray-600'}`}
          >
            <Hotel size={24} strokeWidth={activeTab === 'hotels' ? 2.5 : 2} />
            <span className="text-[10px] font-medium">住宿</span>
          </button>
          
          <button 
            onClick={() => setActiveTab('budget')}
            className={`flex flex-col items-center gap-1 w-16 transition-colors ${activeTab === 'budget' ? 'text-blue-600' : 'text-gray-400 hover:text-gray-600'}`}
          >
            <CreditCard size={24} strokeWidth={activeTab === 'budget' ? 2.5 : 2} />
            <span className="text-[10px] font-medium">記帳</span>
          </button>
        </div>
      </nav>
      
      {/* Safe Area Padding for iPhone */}
      <div className="h-6 bg-white fixed bottom-0 left-0 right-0 z-50 md:hidden"></div>
    </div>
  );
}

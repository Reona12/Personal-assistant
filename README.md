# Personal-assistant
import { useState, useRef, useEffect } from "react";

// Store Data - مع صور من Unsplash
const STORE_MAP = {
  sections: [
    { id: "A", name: "خبز ومخبوزات", color: "#FF9F43", emoji: "🍞", x: 0, y: 0, w: 2, h: 2 },
    { id: "B", name: "ألبان وبيض", color: "#48DBFB", emoji: "🥛", x: 2, y: 0, w: 2, h: 2 },
    { id: "C", name: "لحوم ودواجن", color: "#FF6B6B", emoji: "🥩", x: 4, y: 0, w: 2, h: 2 },
    { id: "D", name: "خضار وفواكه", color: "#1DD1A1", emoji: "🥦", x: 0, y: 2, w: 2, h: 2 },
    { id: "E", name: "معلبات وجاف", color: "#A29BFE", emoji: "🥫", x: 2, y: 2, w: 2, h: 2 },
    { id: "F", name: "مشروبات", color: "#FD79A8", emoji: "🧃", x: 4, y: 2, w: 2, h: 2 },
    { id: "G", name: "وجبات خفيفة", color: "#FFEAA7", emoji: "🍿", x: 0, y: 4, w: 2, h: 2 },
    { id: "H", name: "حلويات وشوكولاته", color: "#FF6B9D", emoji: "🍫", x: 2, y: 4, w: 2, h: 2 },
  ],
};

// Voice
function useVoice({ onResult }) {
  const [listening, setListening] = useState(false);
  const [speaking, setSpeaking] = useState(false);
  const [voiceSupported] = useState(() => "webkitSpeechRecognition" in window);
  const recognitionRef = useRef(null);

  const startListening = () => {
    const SR = window.SpeechRecognition || window.webkitSpeechRecognition;
    if (!SR) return;
    const r = new SR();
    r.lang = "ar-SA";
    r.continuous = false;
    r.onstart = () => setListening(true);
    r.onend = () => setListening(false);
    r.onerror = () => setListening(false);
    r.onresult = (e) => {
      const text = e.results[0][0].transcript;
      onResult(text);
    };
    recognitionRef.current = r;
    r.start();
  };

  const stopListening = () => {
    recognitionRef.current?.stop();
    setListening(false);
  };

  const speak = (text) => {
    window.speechSynthesis.cancel();
    const clean = text.replace(/[•\*#\[\]]/g, "").trim();
    const utter = new SpeechSynthesisUtterance(clean);
    utter.lang = "ar-SA";
    utter.rate = 1.05;
    utter.onstart = () => setSpeaking(true);
    utter.onend = () => setSpeaking(false);
    window.speechSynthesis.speak(utter);
  };

  const stopSpeaking = () => {
    window.speechSynthesis.cancel();
    setSpeaking(false);
  };

  return { listening, speaking, voiceSupported, startListening, stopListening, speak, stopSpeaking };
}

// Store Map
function StoreMap({ highlightSection }) {
  return (
    <div style={{ padding: "16px" }}>
      <div style={{ fontSize: 12, color: "#8899aa", marginBottom: 10, textAlign: "center" }}>
        🗺️ خريطة المتجر
      </div>
      <div style={{
        display: "grid",
        gridTemplateColumns: "repeat(6, 1fr)",
        gridTemplateRows: "repeat(7, 44px)",
        gap: 4,
        background: "#F0F4F8",
        borderRadius: 16,
        padding: 10,
        border: "1px solid #E2E8F0",
      }}>
        {STORE_MAP.sections.map(sec => (
          <div key={sec.id} style={{
            gridColumn: `${sec.x + 1} / span ${sec.w}`,
            gridRow: `${sec.y + 1} / span ${sec.h}`,
            borderRadius: 10,
            background: highlightSection === sec.id ? sec.color : sec.color + "22",
            border: highlightSection === sec.id ? `2px solid ${sec.color}` : `1px solid ${sec.color}44`,
            display: "flex",
            flexDirection: "column",
            alignItems: "center",
            justifyContent: "center",
            transition: "all 0.3s ease",
            boxShadow: highlightSection === sec.id ? `0 0 20px ${sec.color}66` : "none",
          }}>
            <div style={{ fontSize: highlightSection === sec.id ? 22 : 18 }}>{sec.emoji}</div>
            <div style={{
              fontSize: 8,
              color: highlightSection === sec.id ? "#fff" : sec.color,
              fontWeight: 700,
              textAlign: "center",
              lineHeight: 1.1,
              marginTop: 2,
            }}>
              {sec.name}
            </div>
          </div>
        ))}
      </div>
    </div>
  );
}

// Main App
export default function SupermarketRobot() {
  const [tab, setTab] = useState("chat");
  const [messages, setMessages] = useState([{
    role: "assistant",
    text: "مرحباً! 👋 أنا المساعد الشخصي الذكي 🤖\n\nأساعدك في:\n📍 البحث عن أي منتج\n🥗 اقتراحات حسب نظامك\n🍫 حلويات وشوكولاته\n🍿 وجبات خفيفة\n\nاسألني عن أي منتج!",
  }]);
  const [input, setInput] = useState("");
  const [loading, setLoading] = useState(false);
  const [mapHighlight, setMapHighlight] = useState(null);
  const [autoSpeak, setAutoSpeak] = useState(true);
  const messagesEndRef = useRef(null);

  const { listening, speaking, voiceSupported, startListening, stopListening, speak, stopSpeaking } = useVoice({
    onResult: (text) => {
      setInput(text);
      setTimeout(() => sendMessage(text), 300);
    },
  });

  useEffect(() => {
    messagesEndRef.current?.scrollIntoView({ behavior: "smooth" });
  }, [messages]);

  // كل المنتجات مع صورهم
  const responses = {
    "حليب": {
      text: "🥛 الحليب في قسم الألبان B1\n\n🇸🇦 البدائل السعودية:\n✅ المراعي - الأفضل والأشهر\n✅ الندى - اقتصادي\n✅ أرلا - بروتين عالي\n✅ بريمال - تركي الصنع SECTIONS:[B]",
      images: [
        { name: "المراعي", url: "https://images.unsplash.com/photo-1563636619-8785a0a3b1c5?w=150" },
        { name: "الندى", url: "https://images.unsplash.com/photo-1563636619-8785a0a3b1c5?w=150" },
        { name: "أرلا", url: "https://images.unsplash.com/photo-1553530666-ba953a5ad0c1?w=150" },
      ]
    },
    "برينجلز": {
      text: "🍠 برينجلز في قسم الوجبات الخفيفة G\n\n🇸🇦 النكهات المتوفرة:\n✅ الملح والخل\n✅ الجبنة\n✅ البابريكا\n✅ البصل والكريمة SECTIONS:[G]",
      images: [
        { name: "برينجلز ملح", url: "https://images.unsplash.com/photo-1509042239860-f550ce710b93?w=150" },
        { name: "برينجلز جبنة", url: "https://images.unsplash.com/photo-1509042239860-f550ce710b93?w=150" },
        { name: "برينجلز بابريكا", url: "https://images.unsplash.com/photo-1509042239860-f550ce710b93?w=150" },
      ]
    },
    "دوريتس": {
      text: "🌶️ دوريتس في قسم الوجبات الخفيفة G\n\n🇸🇦 النكهات:\n✅ الجبنة\n✅ الحار (ناتشو)\n✅ الملح\n✅ البصل والكريمة SECTIONS:[G]",
      images: [
        { name: "دوريتس جبنة", url: "https://images.unsplash.com/photo-1517987898917-99bbdf3528ca?w=150" },
        { name: "دوريتس حار", url: "https://images.unsplash.com/photo-1517987898917-99bbdf3528ca?w=150" },
      ]
    },
    "فشار": {
      text: "🍿 الفشار في قسم G الوجبات الخفيفة\n\n🇸🇦 أنواع:\n✅ فشار العادي\n✅ فشار بالزبدة\n✅ فشار جبنة\n✅ فشار كراميل SECTIONS:[G]",
      images: [
        { name: "فشار زبدة", url: "https://images.unsplash.com/photo-1585647004861-50e4f9a0ff67?w=150" },
        { name: "فشار جبنة", url: "https://images.unsplash.com/photo-1585647004861-50e4f9a0ff67?w=150" },
      ]
    },
    "شوكولاته": {
      text: "🍫 الشوكولاته في قسم الحلويات H\n\n🇸🇦 الأنواع:\n✅ لينداور - سويسري\n✅ فيريرو روشيه\n✅ كيندر بيض\n✅ نستله\n✅ جوديفا - فاخرة SECTIONS:[H]",
      images: [
        { name: "لينداور", url: "https://images.unsplash.com/photo-1599599810694-b5ac4dd94837?w=150" },
        { name: "فيريرو", url: "https://images.unsplash.com/photo-1599599810694-b5ac4dd94837?w=150" },
        { name: "كيندر", url: "https://images.unsplash.com/photo-1585695733081-84c141bac3f0?w=150" },
        { name: "نستله", url: "https://images.unsplash.com/photo-1599599810694-b5ac4dd94837?w=150" },
      ]
    },
    "شوكولاته فراولة": {
      text: "🍓🍫 شوكولاته بطعم الفراولة في H\n\n🇸🇦 الخيارات:\n✅ لينداور فراولة\n✅ فيريرو روشيه فراولة\n✅ جودي فراولة SECTIONS:[H]",
      images: [
        { name: "لينداور فراولة", url: "https://images.unsplash.com/photo-1577003833154-a92bdbd33d16?w=150" },
        { name: "فيريرو فراولة", url: "https://images.unsplash.com/photo-1599599810694-b5ac4dd94837?w=150" },
      ]
    },
    "خبز": {
      text: "🍞 الخبز في قسم A الخبز والمخبوزات\n\n🇸🇦 الأنواع:\n✅ خبز عربي\n✅ خبز أبيض\n✅ خبز أسمر\n✅ خبز حبة كاملة SECTIONS:[A]",
      images: [
        { name: "خبز عربي", url: "https://images.unsplash.com/photo-1509440159596-0249088772ff?w=150" },
        { name: "خبز أسمر", url: "https://images.unsplash.com/photo-1578985545062-69928b1d9587?w=150" },
      ]
    },
    "بيض": {
      text: "🥚 البيض في الرف B4\n\n🇸🇦 الخيارات:\n✅ بيض عادي\n✅ بيض عضوي\n✅ بيض مدعم بأوميغا 3 SECTIONS:[B]",
      images: [
        { name: "بيض", url: "https://images.unsplash.com/photo-1585985947529-d46cd20a9957?w=150" },
      ]
    },
    "دجاج": {
      text: "🍗 صدر دجاج في C1\n\n🇸🇦 الخيارات:\n✅ دجاج طازج\n✅ دجاج مجمد\n✅ دجاج بدون جلد SECTIONS:[C]",
      images: [
        { name: "صدر دجاج", url: "https://images.unsplash.com/photo-1598103442097-8b74394b95c6?w=150" },
      ]
    },
    "لحم": {
      text: "🥩 اللحم البقري في C2\n\n🇸🇦 الأنواع:\n✅ لحم طازج\n✅ لحم مفروم\n✅ ستيك SECTIONS:[C]",
      images: [
        { name: "لحم بقري", url: "https://images.unsplash.com/photo-1599599810694-b5ac4dd94837?w=150" },
      ]
    },
    "خضار": {
      text: "🥦 الخضار الطازة في قسم D\n\n🇸🇦 متوفر:\n✅ طماطم\n✅ خيار\n✅ بروكلي\n✅ جزر\n✅ بصل SECTIONS:[D]",
      images: [
        { name: "خضار طازة", url: "https://images.unsplash.com/photo-1512621776951-a57141f2eefd?w=150" },
      ]
    },
    "فواكه": {
      text: "🍎 الفواكه الطازة في قسم D\n\n🇸🇦 متوفر:\n✅ تفاح\n✅ برتقال\n✅ موز\n✅ عنب\n✅ أناناس SECTIONS:[D]",
      images: [
        { name: "فواكه", url: "https://images.unsplash.com/photo-1599599810694-b5ac4dd94837?w=150" },
      ]
    },
    "أرز": {
      text: "🍚 الأرز في E1\n\n🇸🇦 الأنواع:\n✅ أرز أبيض\n✅ أرز بسمتي\n✅ أرز بني SECTIONS:[E]",
      images: [
        { name: "أرز", url: "https://images.unsplash.com/photo-1585521537671-36f59c4d3d0b?w=150" },
      ]
    },
    "معكرونة": {
      text: "🍝 المعكرونة في E2\n\n🇸🇦 الأنواع:\n✅ معكرونة عادية\n✅ معكرونة كاملة\n✅ معكرونة خالية من الغلوتين SECTIONS:[E]",
      images: [
        { name: "معكرونة", url: "https://images.unsplash.com/photo-1621996346565-e3dbc646d9a9?w=150" },
      ]
    },
    "ماء": {
      text: "💧 المياه في F1\n\n🇸🇦 الماركات:\n✅ أكوافينا\n✅ نستله بيور لايف\n✅ الرويال\n✅ ماء معدني SECTIONS:[F]",
      images: [
        { name: "ماء", url: "https://images.unsplash.com/photo-1610348793896-44f486c4e74f?w=150" },
      ]
    },
    "عصير": {
      text: "🧃 العصائر في F2\n\n🇸🇦 الخيارات:\n✅ عصير برتقال\n✅ عصير تفاح\n✅ عصير مانجو\n✅ عصير مشكل SECTIONS:[F]",
      images: [
        { name: "عصير", url: "https://images.unsplash.com/photo-1600271886742-f049cd1f2cdc?w=150" },
      ]
    },
    "مكسرات": {
      text: "🥜 المكسرات في G1\n\n🇸🇦 الأنواع:\n✅ فستق سوداني\n✅ لوز\n✅ جوز\n✅ كاجو SECTIONS:[G]",
      images: [
        { name: "مكسرات", url: "https://images.unsplash.com/photo-1585707612212-880e69b4b5d9?w=150" },
      ]
    },
    "شاي": {
      text: "☕ الشاي والقهوة في F3\n\n🇸🇦 الماركات:\n✅ أحمد تي\n✅ ليبتون\n✅ نسكافيه\n✅ لاوازا SECTIONS:[F]",
      images: [
        { name: "شاي", url: "https://images.unsplash.com/photo-1597318372187-2a6aafb75e6e?w=150" },
      ]
    },
    "زيت": {
      text: "🛢️ زيت الزيتون في E3\n\n🇸🇦 الماركات:\n✅ برتولي\n✅ الزيتية\n✅ روسيا\n✅ كابيلا SECTIONS:[E]",
      images: [
        { name: "زيت زيتون", url: "https://images.unsplash.com/photo-1608270861620-7a0be45eae4d?w=150" },
      ]
    },
  };

  const sendMessage = async (text) => {
    if (!text.trim() || loading) return;
    setMessages(prev => [...prev, { role: "user", text }]);
    setInput("");
    setLoading(true);

    await new Promise(r => setTimeout(r, 600));

    let reply = "😊 اسأل عن منتج معين — حليب، برينجلز، شوكولاته، فشار... إلخ";
    let sections = [];
    let images = [];

    for (const [key, value] of Object.entries(responses)) {
      if (text.includes(key)) {
        const responseObj = typeof value === "string" ? { text: value } : value;
        reply = responseObj.text;
        images = responseObj.images || [];
        
        const match = reply.match(/SECTIONS:\[([^\]]*)\]/);
        if (match) {
          sections = match[1].split(",").map(s => s.trim()).filter(Boolean);
          reply = reply.replace(/SECTIONS:\[[^\]]*\]/, "").trim();
        }
        break;
      }
    }

    if (sections.length > 0) setMapHighlight(sections[0]);

    setMessages(prev => [...prev, {
      role: "assistant",
      text: reply,
      highlighted: sections,
      images: images,
    }]);

    if (autoSpeak) speak(reply);
    setLoading(false);
  };

  return (
    <div style={{
      minHeight: "100vh",
      background: "#F5F7FA",
      color: "#1E293B",
      fontFamily: "'Cairo', 'Tajawal', sans-serif",
      direction: "rtl",
      display: "flex",
      flexDirection: "column",
    }}>
      <style>{`
        @import url('https://fonts.googleapis.com/css2?family=Cairo:wght@400;600;700;800;900&display=swap');
        @keyframes fadeIn { from{opacity:0;transform:translateY(8px)} to{opacity:1;transform:none} }
        @keyframes pulse { 0%,100%{opacity:1} 50%{opacity:0.5} }
        @keyframes float { 0%,100%{transform:translateY(0)} 50%{transform:translateY(-4px)} }
        ::-webkit-scrollbar { width: 4px; }
        ::-webkit-scrollbar-track { background: #F5F7FA; }
        ::-webkit-scrollbar-thumb { background: #CBD5E1; }
      `}</style>

      {/* Header */}
      <div style={{
        padding: "16px 20px 12px",
        background: "#FFFFFF",
        borderBottom: "1px solid #E2E8F0",
        display: "flex",
        alignItems: "center",
        justifyContent: "space-between",
        flexShrink: 0,
        boxShadow: "0 2px 8px #00000010",
      }}>
        <div style={{ display: "flex", alignItems: "center", gap: 12 }}>
          <div style={{
            width: 44,
            height: 44,
            borderRadius: 14,
            background: "linear-gradient(135deg, #059669, #0EA5E9)",
            display: "flex",
            alignItems: "center",
            justifyContent: "center",
            fontSize: 22,
            animation: "float 3s ease infinite",
            boxShadow: "0 0 20px #05966950",
          }}>🤖</div>
          <div>
            <div style={{ fontWeight: 900, fontSize: 16 }}>المساعد الشخصي</div>
            <div style={{ fontSize: 11, color: "#059669", display: "flex", alignItems: "center", gap: 4 }}>
              <span style={{ width: 6, height: 6, borderRadius: "50%", background: "#059669", display: "inline-block", animation: "pulse 1.5s infinite" }} />
              {speaking ? "يتحدث..." : listening ? "يستمع..." : "متصل"}
            </div>
          </div>
        </div>

        <button onClick={() => { setAutoSpeak(p => !p); if (speaking) stopSpeaking(); }} style={{
          width: 36, height: 36, borderRadius: 10,
          border: `1px solid ${autoSpeak ? "#059669" : "#E2E8F0"}`,
          background: autoSpeak ? "#05966920" : "#F0F4F8",
          color: autoSpeak ? "#059669" : "#64748B",
          cursor: "pointer", fontSize: 16,
          display: "flex", alignItems: "center", justifyContent: "center",
        }}>
          {autoSpeak ? "🔊" : "🔇"}
        </button>
      </div>

      {/* Tabs */}
      <div style={{
        display: "flex",
        background: "#FFFFFF",
        borderBottom: "1px solid #E2E8F0",
        flexShrink: 0,
      }}>
        {[
          { id: "chat", label: "المساعد", emoji: "🤖" },
          { id: "map", label: "الخريطة", emoji: "🗺️" },
          { id: "diet", label: "نظامي", emoji: "🥗" },
        ].map(t => (
          <button key={t.id} onClick={() => setTab(t.id)} style={{
            flex: 1,
            padding: "12px 8px",
            border: "none",
            borderBottom: tab === t.id ? "2px solid #059669" : "2px solid transparent",
            background: "transparent",
            color: tab === t.id ? "#059669" : "#64748B",
            cursor: "pointer",
            fontSize: 13,
            fontWeight: 700,
            fontFamily: "inherit",
            transition: "all 0.2s",
          }}>
            {t.emoji} {t.label}
          </button>
        ))}
      </div>

      {/* Content */}
      <div style={{ flex: 1, overflow: "hidden", display: "flex", flexDirection: "column" }}>

        {tab === "chat" && (
          <div style={{ flex: 1, display: "flex", flexDirection: "column", overflow: "hidden" }}>
            <div style={{ flex: 1, overflowY: "auto", padding: "16px" }}>
              {messages.map((msg, i) => (
                <div key={i} style={{
                  marginBottom: 16,
                  display: "flex",
                  justifyContent: msg.role === "user" ? "flex-start" : "flex-end",
                  animation: `fadeIn 0.3s ease both`,
                }}>
                  {msg.role === "assistant" && (
                    <div style={{ display: "flex", alignItems: "flex-start", gap: 8, maxWidth: "85%" }}>
                      <div style={{
                        width: 32, height: 32, borderRadius: "50%",
                        background: "linear-gradient(135deg,#059669,#0EA5E9)",
                        display: "flex", alignItems: "center", justifyContent: "center",
                        fontSize: 16, flexShrink: 0, boxShadow: "0 2px 8px #05966950", marginTop: 4,
                      }}>🤖</div>
                      <div style={{ flex: 1 }}>
                        <div style={{
                          padding: "14px 16px",
                          borderRadius: "18px 18px 4px 18px",
                          background: "#FFFFFF",
                          border: "1px solid #E2E8F0",
                          color: "#334155",
                          fontSize: 14,
                          lineHeight: 1.8,
                          whiteSpace: "pre-wrap",
                          boxShadow: "0 2px 8px #00000010",
                        }}>
                          {msg.text}
                        </div>
                        {msg.images && msg.images.length > 0 && (
                          <div style={{
                            display: "grid",
                            gridTemplateColumns: "repeat(auto-fit, minmax(100px, 1fr))",
                            gap: 8,
                            marginTop: 10,
                          }}>
                            {msg.images.map((img, idx) => (
                              <div key={idx} style={{
                                background: "#FFFFFF",
                                border: "1px solid #E2E8F0",
                                borderRadius: 10,
                                padding: 8,
                                textAlign: "center",
                                boxShadow: "0 2px 8px #00000010",
                                overflow: "hidden",
                              }}>
                                <img src={img.url} alt={img.name} style={{
                                  width: "100%",
                                  height: 80,
                                  objectFit: "cover",
                                  borderRadius: 6,
                                  marginBottom: 6,
                                }} />
                                <div style={{ fontSize: 11, fontWeight: 700, color: "#059669", overflow: "hidden", textOverflow: "ellipsis", whiteSpace: "nowrap" }}>
                                  {img.name}
                                </div>
                              </div>
                            ))}
                          </div>
                        )}
                      </div>
                    </div>
                  )}
                  {msg.role === "user" && (
                    <div style={{ display: "flex", alignItems: "flex-end", gap: 8, maxWidth: "80%" }}>
                      <div style={{
                        width: 32, height: 32, borderRadius: "50%",
                        background: "#E2E8F0",
                        display: "flex", alignItems: "center", justifyContent: "center",
                        fontSize: 16, flexShrink: 0,
                      }}>👤</div>
                      <div style={{
                        padding: "12px 16px",
                        borderRadius: "18px 18px 18px 4px",
                        background: "linear-gradient(135deg, #059669, #0EA5E9)",
                        color: "#fff",
                        fontSize: 14,
                        fontWeight: 700,
                        lineHeight: 1.6,
                        boxShadow: "0 2px 8px #05996950",
                      }}>
                        {msg.text}
                      </div>
                    </div>
                  )}
                </div>
              ))}

              {loading && (
                <div style={{ display: "flex", justifyContent: "flex-end", marginBottom: 16, gap: 8, alignItems: "flex-end" }}>
                  <div style={{
                    padding: "14px 18px",
                    borderRadius: "18px 18px 4px 18px",
                    background: "#FFFFFF",
                    border: "1px solid #E2E8F0",
                    display: "flex", gap: 6, alignItems: "center",
                    boxShadow: "0 2px 8px #00000010",
                  }}>
                    {[0, 1, 2].map(d => (
                      <div key={d} style={{
                        width: 8, height: 8, borderRadius: "50%",
                        background: "#059669",
                        animation: `pulse 1.2s ease ${d * 0.2}s infinite`,
                      }} />
                    ))}
                  </div>
                </div>
              )}
              <div ref={messagesEndRef} />
            </div>

            <div style={{
              padding: "12px 16px 16px",
              background: "#FFFFFF",
              borderTop: "1px solid #E2E8F0",
              display: "flex",
              flexDirection: "column",
              gap: 10,
              flexShrink: 0,
            }}>
              {voiceSupported && (
                <button
                  onClick={listening ? stopListening : startListening}
                  disabled={loading}
                  style={{
                    width: "100%",
                    padding: "14px",
                    borderRadius: 16,
                    border: listening ? "2px solid #FF6B6B" : "2px solid #05966644",
                    background: listening ? "linear-gradient(135deg,#FF6B6B,#FF9F43)" : "linear-gradient(135deg,#05966620,#0EA5E920)",
                    color: listening ? "#fff" : "#059669",
                    cursor: "pointer",
                    fontSize: 15,
                    fontWeight: 800,
                    fontFamily: "inherit",
                    display: "flex",
                    alignItems: "center",
                    justifyContent: "center",
                    gap: 10,
                    transition: "all 0.3s",
                    boxShadow: listening ? "0 0 30px #FF6B6B66" : "0 0 16px #05966622",
                    animation: listening ? "pulse 0.8s infinite" : "none",
                  }}
                >
                  <span style={{ fontSize: 24 }}>{listening ? "⏹️" : "🎙️"}</span>
                  {listening ? "اضغط لإيقاف" : "اضغط وتكلم"}
                </button>
              )}

              <div style={{ display: "flex", gap: 10 }}>
                <textarea
                  rows={1}
                  style={{
                    flex: 1,
                    padding: "12px 16px",
                    borderRadius: 16,
                    border: "1px solid #E2E8F0",
                    background: "#F0F4F8",
                    color: "#1E293B",
                    fontSize: 14,
                    fontFamily: "inherit",
                    outline: "none",
                    direction: "rtl",
                    maxHeight: 100,
                    resize: "none",
                  }}
                  placeholder="اكتب: حليب، برينجلز، شوكولاته، فشار..."
                  value={input}
                  onChange={e => setInput(e.target.value)}
                  onKeyDown={e => { if (e.key === "Enter" && !e.shiftKey) { e.preventDefault(); sendMessage(input); } }}
                />
                <button
                  onClick={() => sendMessage(input)}
                  disabled={!input.trim() || loading}
                  style={{
                    width: 48, height: 48,
                    borderRadius: 14,
                    border: "none",
                    background: input.trim() && !loading ? "linear-gradient(135deg,#059669,#0EA5E9)" : "#E2E8F0",
                    color: input.trim() && !loading ? "#fff" : "#94A3B8",
                    cursor: input.trim() && !loading ? "pointer" : "default",
                    fontSize: 20,
                    display: "flex", alignItems: "center", justifyContent: "center",
                    flexShrink: 0,
                    transition: "all 0.2s",
                    boxShadow: input.trim() ? "0 4px 16px #05966640" : "none",
                  }}>
                  ←
                </button>
              </div>
            </div>
          </div>
        )}

        {tab === "map" && (
          <div style={{ flex: 1, overflowY: "auto" }}>
            <StoreMap highlightSection={mapHighlight} />
          </div>
        )}

        {tab === "diet" && (
          <div style={{ flex: 1, overflowY: "auto", padding: "16px" }}>
            <div style={{ marginBottom: 16 }}>
              <div style={{ fontSize: 18, fontWeight: 800, marginBottom: 4 }}>اختر نظامك 🥗</div>
              <div style={{ fontSize: 13, color: "#64748B" }}>منتجات مناسبة لأهدافك الصحية</div>
            </div>

            <div style={{ display: "grid", gridTemplateColumns: "1fr 1fr", gap: 10 }}>
              {[
                { emoji: "🥑", label: "كيتو", products: ["خبز كيتو", "بيض", "لحم", "أفوكادو", "مكسرات"] },
                { emoji: "💪", label: "بروتين", products: ["بيض", "دجاج", "لحم", "سمك", "حليب"] },
              ].map((diet, i) => (
                <div key={i} style={{
                  background: "#FFFFFF",
                  border: "1px solid #E2E8F0",
                  borderRadius: 14,
                  padding: 14,
                  boxShadow: "0 2px 8px #00000010",
                }}>
                  <div style={{ fontSize: 24, marginBottom: 8 }}>{diet.emoji}</div>
                  <div style={{ fontSize: 14, fontWeight: 800, marginBottom: 10, color: "#059669" }}>
                    {diet.label}
                  </div>
                  <div style={{ display: "flex", flexDirection: "column", gap: 6 }}>
                    {diet.products.map((p, pi) => (
                      <div key={pi} style={{ fontSize: 12, color: "#64748B" }}>
                        ✅ {p}
                      </div>
                    ))}
                  </div>
                </div>
              ))}
            </div>
          </div>
        )}
      </div>
    </div>
  );
}

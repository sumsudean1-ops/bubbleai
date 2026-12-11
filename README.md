<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Bubble AI</title>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&display=swap" rel="stylesheet" />
  <script src="https://cdn.tailwindcss.com"></script>
  <script>
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: {
            sans: ['Inter', 'system-ui', '-apple-system', 'sans-serif']
          }
        }
      }
    };
  </script>
  <style>
    body {
      font-family: 'Inter', system-ui, -apple-system, sans-serif;
      background: linear-gradient(135deg, #0284c7 0%, #1d4ed8 55%, #1e3a8a 100%);
      overflow-x: hidden;
    }

    #chatMessages::-webkit-scrollbar,
    #adminChatTranscript::-webkit-scrollbar,
    .overflow-y-auto::-webkit-scrollbar {
      width: 6px;
      height: 6px;
    }

    #chatMessages::-webkit-scrollbar-thumb,
    #adminChatTranscript::-webkit-scrollbar-thumb,
    .overflow-y-auto::-webkit-scrollbar-thumb {
      background: rgba(59, 130, 246, 0.35);
      border-radius: 9999px;
    }

    .bubble-bg-layer {
      position: fixed;
      inset: 0;
      pointer-events: none;
      overflow: hidden;
      z-index: 0;
    }

    @keyframes floatBubble {
      0% {
        transform: translateY(0) translateX(0) scale(0.95);
        opacity: 0;
      }
      15% {
        opacity: 0.75;
      }
      50% {
        transform: translateY(-55vh) translateX(18px) scale(1);
        opacity: 0.6;
      }
      85% {
        opacity: 0.45;
      }
      100% {
        transform: translateY(-115vh) translateX(-14px) scale(1.05);
        opacity: 0;
      }
    }

    .floating-bubble {
      position: absolute;
      bottom: -120px;
      border-radius: 9999px;
      background: radial-gradient(circle at 30% 30%, rgba(255, 255, 255, 0.52), rgba(186, 230, 253, 0.14) 55%, rgba(56, 189, 248, 0.06) 100%);
      border: 1px solid rgba(255, 255, 255, 0.32);
      box-shadow: inset 0 0 18px rgba(255, 255, 255, 0.22), 0 8px 24px rgba(15, 23, 42, 0.12);
      animation: floatBubble linear infinite;
    }

    @keyframes bubblePop {
      0% {
        opacity: 0;
        transform: translateY(6px) scale(0.98);
      }
      100% {
        opacity: 1;
        transform: translateY(0) scale(1);
      }
    }

    .bubble-pop {
      animation: bubblePop 0.2s ease-out forwards;
    }
  </style>
</head>
<body class="min-h-screen flex items-center justify-center p-2 sm:p-4 md:p-6 text-slate-800">
  <!-- Lively Animated Bubble Background -->
  <div id="bubbleBgLayer" class="bubble-bg-layer" aria-hidden="true">
    <span class="floating-bubble" style="left: 6%; width: 54px; height: 54px; animation-duration: 15s; animation-delay: -2s;"></span>
    <span class="floating-bubble" style="left: 16%; width: 28px; height: 28px; animation-duration: 12s; animation-delay: -7s;"></span>
    <span class="floating-bubble" style="left: 28%; width: 82px; height: 82px; animation-duration: 21s; animation-delay: -11s;"></span>
    <span class="floating-bubble" style="left: 42%; width: 36px; height: 36px; animation-duration: 14s; animation-delay: -4s;"></span>
    <span class="floating-bubble" style="left: 56%; width: 68px; height: 68px; animation-duration: 19s; animation-delay: -15s;"></span>
    <span class="floating-bubble" style="left: 70%; width: 24px; height: 24px; animation-duration: 11s; animation-delay: -5s;"></span>
    <span class="floating-bubble" style="left: 81%; width: 92px; height: 92px; animation-duration: 23s; animation-delay: -9s;"></span>
    <span class="floating-bubble" style="left: 91%; width: 44px; height: 44px; animation-duration: 16s; animation-delay: -13s;"></span>
  </div>

  <!-- Main Chat App Container -->
  <div class="relative z-10 w-full max-w-3xl h-[92vh] sm:h-[86vh] bg-white/95 backdrop-blur rounded-2xl shadow-2xl border border-blue-200/80 flex flex-col overflow-hidden">
    <!-- Top Header -->
    <header class="px-4 sm:px-6 py-4 bg-white border-b border-blue-100 flex flex-wrap items-center justify-between gap-2 shrink-0">
      <div class="flex items-center gap-3">
        <div class="w-10 h-10 rounded-full bg-blue-600 text-white flex items-center justify-center font-bold text-lg shadow-sm">
          B
        </div>
        <div>
          <h1 class="font-semibold text-base sm:text-lg text-slate-900 leading-tight">Bubble AI</h1>
          <p id="statusText" class="text-xs text-emerald-600 font-medium flex items-center gap-1.5">
            <span class="w-2 h-2 rounded-full bg-emerald-500 inline-block"></span>
            Online &bull; Ready to chat
          </p>
        </div>
      </div>

      <div class="flex items-center gap-2 flex-wrap">
        <span id="roleBadge" class="text-xs px-2.5 py-1 rounded-full bg-blue-50 text-blue-700 border border-blue-200 font-medium">
          Guest
        </span>
        <button
          id="adminBtn"
          type="button"
          class="hidden px-3 py-1.5 text-xs sm:text-sm font-medium text-blue-700 bg-blue-50 hover:bg-blue-100 rounded-lg border border-blue-200 transition cursor-pointer"
        >
          Admin
        </button>
        <button
          id="authOpenBtn"
          type="button"
          class="px-3 py-1.5 text-xs sm:text-sm font-medium text-blue-700 hover:bg-blue-50 rounded-lg border border-blue-200 transition cursor-pointer"
        >
          Log In / Register
        </button>
        <button
          id="logoutBtn"
          type="button"
          class="hidden px-3 py-1.5 text-xs sm:text-sm font-medium text-slate-600 hover:text-slate-900 hover:bg-slate-100 rounded-lg border border-slate-200 transition cursor-pointer"
        >
          Log Out
        </button>
        <button
          id="resetBtn"
          type="button"
          title="Clear conversation"
          class="px-3 py-1.5 text-xs sm:text-sm font-medium text-slate-600 hover:text-slate-900 hover:bg-slate-100 rounded-lg border border-slate-200 transition cursor-pointer"
        >
          New Chat
        </button>
      </div>
    </header>

    <!-- Chat Messages Container -->
    <main id="chatMessages" class="flex-1 overflow-y-auto px-4 sm:px-6 py-5 space-y-4 bg-blue-50/50">
      <!-- Messages are rendered here dynamically -->
    </main>

    <!-- Typing Indicator -->
    <div id="typingIndicator" class="hidden px-6 py-2 bg-blue-50/50 border-t border-blue-100 shrink-0">
      <div class="flex items-center gap-2 text-xs text-blue-700 font-medium">
        <span class="w-2 h-2 rounded-full bg-blue-500 animate-bounce"></span>
        <span class="w-2 h-2 rounded-full bg-blue-500 animate-bounce [animation-delay:0.15s]"></span>
        <span class="w-2 h-2 rounded-full bg-blue-500 animate-bounce [animation-delay:0.3s]"></span>
        <span>Bubble AI is thinking...</span>
      </div>
    </div>

    <!-- Single Prompt Input Box -->
    <footer class="p-3 sm:p-4 bg-white border-t border-blue-100 shrink-0">
      <form id="chatForm" class="flex items-end gap-2 sm:gap-3">
        <div class="flex-1 relative">
          <textarea
            id="messageInput"
            rows="1"
            placeholder="Type a message..."
            class="w-full resize-none rounded-xl border border-slate-300 focus:border-blue-500 focus:ring-2 focus:ring-blue-500/20 outline-none px-4 py-3 text-sm sm:text-base text-slate-800 placeholder-slate-400 max-h-36 leading-relaxed transition"
          ></textarea>
        </div>
        <button
          id="sendBtn"
          type="submit"
          disabled
          class="px-4 sm:px-5 py-3 rounded-xl bg-blue-600 hover:bg-blue-700 disabled:bg-slate-300 disabled:cursor-not-allowed text-white font-medium text-sm sm:text-base transition shadow-sm shrink-0 cursor-pointer"
        >
          Send
        </button>
      </form>
      <div class="mt-2 flex items-center justify-between text-[11px] text-slate-400 px-1">
        <span>Press Enter to send &bull; Shift + Enter for new line</span>
        <span id="charCount">0 / 2000</span>
      </div>
    </footer>
  </div>

  <!-- Log In / Register Modal -->
  <div id="authModal" class="hidden fixed inset-0 z-50 bg-slate-900/50 backdrop-blur-xs flex items-center justify-center p-4">
    <div class="w-full max-w-md bg-white rounded-2xl shadow-2xl border border-blue-100 p-6 space-y-4">
      <div class="flex items-center justify-between">
        <h2 id="authModalTitle" class="text-lg font-semibold text-slate-900">Log In to Bubble AI</h2>
        <button id="authCloseBtn" type="button" class="text-slate-400 hover:text-slate-700 text-lg font-bold px-2 cursor-pointer">&times;</button>
      </div>

      <div class="grid grid-cols-2 gap-2 bg-blue-50 p-1 rounded-xl">
        <button id="tabLogin" type="button" class="py-1.5 text-sm font-medium rounded-lg bg-blue-600 text-white cursor-pointer">Log In</button>
        <button id="tabRegister" type="button" class="py-1.5 text-sm font-medium rounded-lg text-blue-700 hover:bg-blue-100 cursor-pointer">Register</button>
      </div>

      <form id="authForm" class="space-y-3">
        <div>
          <label for="authName" class="block text-xs font-medium text-slate-700 mb-1">Username or Name</label>
          <input id="authName" type="text" required placeholder="e.g. Alex or sumsudean" class="w-full rounded-xl border border-slate-300 focus:border-blue-500 focus:ring-2 focus:ring-blue-500/20 outline-none px-3.5 py-2.5 text-sm" />
        </div>
        <div>
          <label for="authPassword" class="block text-xs font-medium text-slate-700 mb-1">Password</label>
          <input id="authPassword" type="password" required placeholder="Enter password" class="w-full rounded-xl border border-slate-300 focus:border-blue-500 focus:ring-2 focus:ring-blue-500/20 outline-none px-3.5 py-2.5 text-sm" />
        </div>
        <p id="authFeedback" class="text-xs text-rose-600 min-h-[16px]"></p>
        <button id="authSubmitBtn" type="submit" class="w-full py-2.5 rounded-xl bg-blue-600 hover:bg-blue-700 text-white font-medium text-sm transition cursor-pointer">
          Log In
        </button>
      </form>
      <p class="text-[11px] text-slate-400 text-center">Admin account: <span class="font-medium text-slate-600">sumsudean</span></p>
    </div>
  </div>

  <!-- Admin Panel Modal -->
  <div id="adminModal" class="hidden fixed inset-0 z-50 bg-slate-900/50 backdrop-blur-xs flex items-center justify-center p-4">
    <div class="w-full max-w-2xl max-h-[88vh] bg-white rounded-2xl shadow-2xl border border-blue-100 p-5 sm:p-6 flex flex-col gap-4 overflow-hidden">
      <div class="flex items-center justify-between border-b border-slate-100 pb-3 shrink-0">
        <div>
          <h2 class="text-lg font-semibold text-slate-900">Admin Console</h2>
          <p class="text-xs text-slate-500">Manage roles, inspect user chats, and teach Bubble AI</p>
        </div>
        <button id="adminCloseBtn" type="button" class="text-slate-400 hover:text-slate-700 text-lg font-bold px-2 cursor-pointer">&times;</button>
      </div>

      <div id="adminStats" class="grid grid-cols-3 gap-2.5 text-sm shrink-0"></div>

      <!-- Admin Navigation Tabs -->
      <div class="grid grid-cols-3 gap-2 bg-blue-50 p-1 rounded-xl shrink-0">
        <button id="adminTabUsers" type="button" class="py-1.5 text-xs sm:text-sm font-medium rounded-lg bg-blue-600 text-white cursor-pointer">
          Users &amp; Roles
        </button>
        <button id="adminTabChats" type="button" class="py-1.5 text-xs sm:text-sm font-medium rounded-lg text-blue-700 hover:bg-blue-100 cursor-pointer">
          User Chats
        </button>
        <button id="adminTabTeach" type="button" class="py-1.5 text-xs sm:text-sm font-medium rounded-lg text-blue-700 hover:bg-blue-100 cursor-pointer">
          Teach AI
        </button>
      </div>

      <!-- Tab Content Area -->
      <div class="flex-1 overflow-y-auto pr-1 space-y-4">
        <!-- Users & Role Promotion Section -->
        <div id="adminSectionUsers" class="space-y-2">
          <h3 class="text-xs font-semibold uppercase tracking-wider text-slate-500">Registered Accounts &amp; Admin Access</h3>
          <div id="adminUserList" class="divide-y divide-slate-100 border border-slate-200 rounded-xl bg-slate-50/60"></div>
        </div>

        <!-- User Chats Viewer Section -->
        <div id="adminSectionChats" class="hidden space-y-3">
          <div class="flex flex-wrap items-center justify-between gap-2">
            <h3 class="text-xs font-semibold uppercase tracking-wider text-slate-500">Inspect Conversations</h3>
            <select id="adminChatUserSelect" class="rounded-lg border border-slate-300 bg-white px-3 py-1.5 text-xs sm:text-sm text-slate-800 focus:border-blue-500 outline-none"></select>
          </div>
          <div id="adminChatTranscript" class="max-h-72 overflow-y-auto p-3 space-y-2.5 rounded-xl border border-slate-200 bg-blue-50/40 text-xs sm:text-sm"></div>
        </div>

        <!-- Teach AI Section -->
        <div id="adminSectionTeach" class="hidden space-y-4">
          <form id="teachAiForm" class="space-y-3 p-3.5 rounded-xl border border-blue-100 bg-blue-50/40">
            <h3 class="text-xs font-semibold uppercase tracking-wider text-blue-800">Add New Knowledge</h3>
            <div>
              <label for="teachTriggerInput" class="block text-xs font-medium text-slate-700 mb-1">Trigger Phrase or Topic</label>
              <input id="teachTriggerInput" type="text" required placeholder="e.g. exam tips or favorite color" class="w-full rounded-xl border border-slate-300 bg-white focus:border-blue-500 focus:ring-2 focus:ring-blue-500/20 outline-none px-3 py-2 text-xs sm:text-sm" />
            </div>
            <div>
              <label for="teachResponseInput" class="block text-xs font-medium text-slate-700 mb-1">Bubble AI Reply</label>
              <textarea id="teachResponseInput" rows="2" required placeholder="What should Bubble AI say when this topic comes up?" class="w-full rounded-xl border border-slate-300 bg-white focus:border-blue-500 focus:ring-2 focus:ring-blue-500/20 outline-none px-3 py-2 text-xs sm:text-sm resize-none"></textarea>
            </div>
            <div class="flex items-center justify-between gap-2">
              <span id="teachFeedback" class="text-xs text-emerald-700 font-medium"></span>
              <button type="submit" class="px-4 py-2 rounded-xl bg-blue-600 hover:bg-blue-700 text-white text-xs sm:text-sm font-medium transition cursor-pointer">
                Save Lesson
              </button>
            </div>
          </form>

          <!-- Teach From Link Form -->
          <form id="teachLinkForm" class="space-y-3 p-3.5 rounded-xl border border-sky-200 bg-sky-50/50">
            <h3 class="text-xs font-semibold uppercase tracking-wider text-sky-900">Learn From a Link (URL)</h3>
            <div>
              <label for="teachLinkUrlInput" class="block text-xs font-medium text-slate-700 mb-1">Web Link (https://...)</label>
              <input id="teachLinkUrlInput" type="url" required placeholder="https://example.com/article" class="w-full rounded-xl border border-slate-300 bg-white focus:border-blue-500 focus:ring-2 focus:ring-blue-500/20 outline-none px-3 py-2 text-xs sm:text-sm" />
            </div>
            <div>
              <label for="teachLinkTopicInput" class="block text-xs font-medium text-slate-700 mb-1">Topic / Keywords (Optional)</label>
              <input id="teachLinkTopicInput" type="text" placeholder="Auto-filled from link or page title if left blank" class="w-full rounded-xl border border-slate-300 bg-white focus:border-blue-500 focus:ring-2 focus:ring-blue-500/20 outline-none px-3 py-2 text-xs sm:text-sm" />
            </div>
            <div>
              <label for="teachLinkSummaryInput" class="block text-xs font-medium text-slate-700 mb-1">Key Takeaways / Notes From Link</label>
              <textarea id="teachLinkSummaryInput" rows="2" placeholder="Paste key facts or summary here (optional — we will also try to read the page text)" class="w-full rounded-xl border border-slate-300 bg-white focus:border-blue-500 focus:ring-2 focus:ring-blue-500/20 outline-none px-3 py-2 text-xs sm:text-sm resize-none"></textarea>
            </div>
            <div class="flex items-center justify-between gap-2">
              <span id="teachLinkFeedback" class="text-xs text-sky-800 font-medium"></span>
              <button id="teachLinkSubmitBtn" type="submit" class="px-4 py-2 rounded-xl bg-sky-600 hover:bg-sky-700 text-white text-xs sm:text-sm font-medium transition cursor-pointer">
                Learn From Link
              </button>
            </div>
          </form>

          <div class="space-y-2">
            <h3 class="text-xs font-semibold uppercase tracking-wider text-slate-500">Learned Lessons &amp; Links</h3>
            <div id="taughtKnowledgeList" class="divide-y divide-slate-100 border border-slate-200 rounded-xl bg-slate-50/60"></div>
          </div>
        </div>
      </div>
    </div>
  </div>

  <script>
    // Safe fallback storage when sessionStorage is restricted (e.g., sandboxed iframes)
    const memoryStorage = new Map();

    function readSessionValue(key) {
      try {
        return window.sessionStorage.getItem(key);
      } catch (err) {
        return memoryStorage.has(key) ? memoryStorage.get(key) : null;
      }
    }

    function writeSessionValue(key, value) {
      try {
        window.sessionStorage.setItem(key, value);
      } catch (err) {
        memoryStorage.set(key, value);
      }
    }

    function removeSessionValue(key) {
      try {
        window.sessionStorage.removeItem(key);
      } catch (err) {
        memoryStorage.delete(key);
      }
    }

    const GUEST_STORAGE_KEY = 'bubble_ai_guest_messages_v1';
    const USERS_STORAGE_KEY = 'bubble_ai_users_v1';
    const SESSION_USER_KEY = 'bubble_ai_current_user_v1';
    const TAUGHT_KNOWLEDGE_KEY = 'bubble_ai_taught_knowledge_v1';
    const ADMIN_USERNAME = 'sumsudean';
    const ADMIN_PASSWORD = 'dontaskmeidk';
    const MAX_CHARS = 2000;

    const chatMessagesEl = document.getElementById('chatMessages');
    const chatFormEl = document.getElementById('chatForm');
    const messageInputEl = document.getElementById('messageInput');
    const sendBtnEl = document.getElementById('sendBtn');
    const resetBtnEl = document.getElementById('resetBtn');
    const typingIndicatorEl = document.getElementById('typingIndicator');
    const charCountEl = document.getElementById('charCount');
    const statusTextEl = document.getElementById('statusText');

    const roleBadgeEl = document.getElementById('roleBadge');
    const adminBtnEl = document.getElementById('adminBtn');
    const authOpenBtnEl = document.getElementById('authOpenBtn');
    const logoutBtnEl = document.getElementById('logoutBtn');

    const authModalEl = document.getElementById('authModal');
    const authCloseBtnEl = document.getElementById('authCloseBtn');
    const authModalTitleEl = document.getElementById('authModalTitle');
    const tabLoginEl = document.getElementById('tabLogin');
    const tabRegisterEl = document.getElementById('tabRegister');
    const authFormEl = document.getElementById('authForm');
    const authNameEl = document.getElementById('authName');
    const authPasswordEl = document.getElementById('authPassword');
    const authFeedbackEl = document.getElementById('authFeedback');
    const authSubmitBtnEl = document.getElementById('authSubmitBtn');

    const adminModalEl = document.getElementById('adminModal');
    const adminCloseBtnEl = document.getElementById('adminCloseBtn');
    const adminStatsEl = document.getElementById('adminStats');
    const adminUserListEl = document.getElementById('adminUserList');
    const adminTabUsersEl = document.getElementById('adminTabUsers');
    const adminTabChatsEl = document.getElementById('adminTabChats');
    const adminTabTeachEl = document.getElementById('adminTabTeach');
    const adminSectionUsersEl = document.getElementById('adminSectionUsers');
    const adminSectionChatsEl = document.getElementById('adminSectionChats');
    const adminSectionTeachEl = document.getElementById('adminSectionTeach');
    const adminChatUserSelectEl = document.getElementById('adminChatUserSelect');
    const adminChatTranscriptEl = document.getElementById('adminChatTranscript');
    const teachAiFormEl = document.getElementById('teachAiForm');
    const teachTriggerInputEl = document.getElementById('teachTriggerInput');
    const teachResponseInputEl = document.getElementById('teachResponseInput');
    const teachFeedbackEl = document.getElementById('teachFeedback');
    const teachLinkFormEl = document.getElementById('teachLinkForm');
    const teachLinkUrlInputEl = document.getElementById('teachLinkUrlInput');
    const teachLinkTopicInputEl = document.getElementById('teachLinkTopicInput');
    const teachLinkSummaryInputEl = document.getElementById('teachLinkSummaryInput');
    const teachLinkFeedbackEl = document.getElementById('teachLinkFeedback');
    const teachLinkSubmitBtnEl = document.getElementById('teachLinkSubmitBtn');
    const taughtKnowledgeListEl = document.getElementById('taughtKnowledgeList');

    let messages = [];
    let isGenerating = false;
    let authMode = 'login';
    let currentUser = null;
    let activeAdminTab = 'users';

    const WELCOME_MESSAGE = {
      id: 'welcome-msg',
      sender: 'ai',
      text: "Hi there! I'm Bubble AI. Ask me a question, brainstorm ideas, or just say hello!",
      timestamp: Date.now()
    };

    function formatTime(ts) {
      try {
        return new Date(ts).toLocaleTimeString([], { hour: '2-digit', minute: '2-digit' });
      } catch (err) {
        return '';
      }
    }

    function createMessageBubble(msg) {
      const isUser = msg.sender === 'user';
      const wrapper = document.createElement('div');
      wrapper.className = `flex ${isUser ? 'justify-end' : 'justify-start'} bubble-pop`;

      const bubble = document.createElement('div');
      bubble.className = isUser
        ? 'max-w-[82%] sm:max-w-[72%] rounded-2xl rounded-br-sm bg-blue-600 text-white px-4 py-2.5 shadow-sm'
        : 'max-w-[82%] sm:max-w-[72%] rounded-2xl rounded-bl-sm bg-white text-slate-800 border border-blue-100 px-4 py-2.5 shadow-xs';

      const textEl = document.createElement('div');
      textEl.className = 'text-sm sm:text-base whitespace-pre-wrap break-words leading-relaxed';
      textEl.textContent = msg.text;

      const metaEl = document.createElement('div');
      metaEl.className = `mt-1 text-[10px] ${isUser ? 'text-blue-100 text-right' : 'text-slate-400 text-left'}`;
      metaEl.textContent = formatTime(msg.timestamp || Date.now());

      bubble.appendChild(textEl);
      bubble.appendChild(metaEl);
      wrapper.appendChild(bubble);
      return wrapper;
    }

    function renderMessages() {
      chatMessagesEl.innerHTML = '';
      const list = Array.isArray(messages) && messages.length > 0
        ? messages
        : [{ ...WELCOME_MESSAGE, timestamp: Date.now() }];

      list.forEach((msg) => {
        chatMessagesEl.appendChild(createMessageBubble(msg));
      });

      chatMessagesEl.scrollTop = chatMessagesEl.scrollHeight;
    }

    function appendMessage(msg) {
      messages.push(msg);
      saveMessages();
      chatMessagesEl.appendChild(createMessageBubble(msg));
      chatMessagesEl.scrollTop = chatMessagesEl.scrollHeight;
    }

    function setTyping(active) {
      isGenerating = Boolean(active);
      typingIndicatorEl.classList.toggle('hidden', !isGenerating);
      if (statusTextEl) {
        statusTextEl.innerHTML = isGenerating
          ? '<span class="w-2 h-2 rounded-full bg-blue-500 animate-pulse inline-block"></span> Thinking...'
          : '<span class="w-2 h-2 rounded-full bg-emerald-500 inline-block"></span> Online &bull; Ready to chat';
      }
      updateSendButtonState();
    }

    function loadUsers() {
      try {
        const raw = readSessionValue(USERS_STORAGE_KEY);
        const parsed = raw ? JSON.parse(raw) : [];
        return Array.isArray(parsed) ? parsed : [];
      } catch (err) {
        return [];
      }
    }

    function saveUsers(users) {
      try {
        writeSessionValue(USERS_STORAGE_KEY, JSON.stringify(users));
      } catch (err) {
        // Ignore storage errors
      }
    }

    function ensureSeededAdmin(users) {
      const list = Array.isArray(users) ? [...users] : [];
      const idx = list.findIndex((u) => u && typeof u.username === 'string' && u.username.toLowerCase() === ADMIN_USERNAME);
      if (idx === -1) {
        list.unshift({
          username: ADMIN_USERNAME,
          password: ADMIN_PASSWORD,
          role: 'admin'
        });
        saveUsers(list);
      } else if (list[idx].role !== 'admin') {
        list[idx] = { ...list[idx], role: 'admin' };
        saveUsers(list);
      }
      return list;
    }

    function loadTaughtKnowledge() {
      try {
        const raw = readSessionValue(TAUGHT_KNOWLEDGE_KEY);
        const parsed = raw ? JSON.parse(raw) : [];
        return Array.isArray(parsed)
          ? parsed.filter(
              (item) =>
                item &&
                (typeof item.trigger === 'string' || typeof item.url === 'string') &&
                typeof item.reply === 'string'
            )
          : [];
      } catch (err) {
        return [];
      }
    }

    function normalizeHttpUrl(rawUrl) {
      try {
        const parsed = new URL(String(rawUrl || '').trim());
        if (parsed.protocol === 'http:' || parsed.protocol === 'https:') {
          return parsed.toString();
        }
        return null;
      } catch (err) {
        return null;
      }
    }

    function deriveTopicFromUrl(urlStr) {
      try {
        const u = new URL(urlStr);
        const slug = u.pathname
          .split('/')
          .filter(Boolean)
          .pop() || u.hostname;
        return slug
          .replace(/[-_]+/g, ' ')
          .replace(/\.[a-z0-9]{1,5}$/i, '')
          .trim() || u.hostname;
      } catch (err) {
        return urlStr;
      }
    }

    async function fetchLinkContent(urlStr) {
      // Attempt direct fetch first; fall back gracefully when CORS or offline blocks it
      try {
        const controller = new AbortController();
        const timer = setTimeout(() => controller.abort(), 5000);
        const res = await fetch(urlStr, { signal: controller.signal });
        clearTimeout(timer);
        if (!res.ok) {
          return { title: '', excerpt: '' };
        }
        const contentType = res.headers.get('content-type') || '';
        const rawText = await res.text();

        if (contentType.includes('text/html') || /<html|<body|<title/i.test(rawText)) {
          const doc = new DOMParser().parseFromString(rawText, 'text/html');
          doc.querySelectorAll('script, style, noscript, iframe, svg').forEach((el) => el.remove());
          const title = (doc.querySelector('title')?.textContent || '').trim();
          const bodyText = (doc.body?.innerText || doc.body?.textContent || '')
            .replace(/\s+/g, ' ')
            .trim();
          return {
            title,
            excerpt: bodyText.slice(0, 420)
          };
        }

        const cleaned = rawText.replace(/\s+/g, ' ').trim();
        return {
          title: '',
          excerpt: cleaned.slice(0, 420)
        };
      } catch (err) {
        return { title: '', excerpt: '' };
      }
    }

    function saveTaughtKnowledge(items) {
      try {
        writeSessionValue(TAUGHT_KNOWLEDGE_KEY, JSON.stringify(items));
      } catch (err) {
        // Ignore storage errors
      }
    }

    function getChatStorageKeyForUsername(username) {
      if (!username) return GUEST_STORAGE_KEY;
      return `bubble_ai_user_messages_${encodeURIComponent(username.toLowerCase())}`;
    }

    function getChatStorageKey() {
      if (!currentUser) return GUEST_STORAGE_KEY;
      return getChatStorageKeyForUsername(currentUser.username);
    }

    function loadMessagesForUser(username) {
      try {
        const raw = readSessionValue(getChatStorageKeyForUsername(username));
        if (!raw) return [{ ...WELCOME_MESSAGE, timestamp: Date.now() }];
        const parsed = JSON.parse(raw);
        if (Array.isArray(parsed) && parsed.length > 0) {
          return parsed.filter(
            (m) => m && typeof m.text === 'string' && (m.sender === 'user' || m.sender === 'ai')
          );
        }
      } catch (err) {
        // Fallback to default welcome message on malformed data
      }
      return [{ ...WELCOME_MESSAGE, timestamp: Date.now() }];
    }

    function saveMessages() {
      try {
        writeSessionValue(getChatStorageKey(), JSON.stringify(messages));
      } catch (err) {
        // Ignore storage quota or privacy mode errors
      }
    }

    function loadMessages() {
      return loadMessagesForUser(currentUser ? currentUser.username : null);
    }

    function saveMessages() {
      try {
        writeSessionValue(getChatStorageKey(), JSON.stringify(messages));
      } catch (err) {
        // Ignore storage quota or privacy mode errors
      }
    }

    function loadMessages() {
      try {
        const raw = readSessionValue(getChatStorageKey());
        if (!raw) return [{ ...WELCOME_MESSAGE, timestamp: Date.now() }];
        const parsed = JSON.parse(raw);
        if (Array.isArray(parsed) && parsed.length > 0) {
          return parsed.filter(
            (m) => m && typeof m.text === 'string' && (m.sender === 'user' || m.sender === 'ai')
          );
        }
      } catch (err) {
        // Fallback to default welcome message on malformed data
      }
      return [{ ...WELCOME_MESSAGE, timestamp: Date.now() }];
    }

    function updateAuthUI() {
      if (!currentUser) {
        roleBadgeEl.textContent = 'Guest';
        roleBadgeEl.className = 'text-xs px-2.5 py-1 rounded-full bg-blue-50 text-blue-700 border border-blue-200 font-medium';
        adminBtnEl.classList.add('hidden');
        logoutBtnEl.classList.add('hidden');
        authOpenBtnEl.classList.remove('hidden');
        return;
      }

      const isAdmin = currentUser.role === 'admin';
      roleBadgeEl.textContent = isAdmin ? `Admin (${currentUser.username})` : currentUser.username;
      roleBadgeEl.className = isAdmin
        ? 'text-xs px-2.5 py-1 rounded-full bg-blue-600 text-white font-medium'
        : 'text-xs px-2.5 py-1 rounded-full bg-sky-100 text-sky-800 border border-sky-200 font-medium';

      adminBtnEl.classList.toggle('hidden', !isAdmin);
      logoutBtnEl.classList.remove('hidden');
      authOpenBtnEl.classList.add('hidden');
    }

    function setAuthMode(mode) {
      authMode = mode;
      const isLogin = mode === 'login';
      authModalTitleEl.textContent = isLogin ? 'Log In to Bubble AI' : 'Create a Bubble AI Account';
      authSubmitBtnEl.textContent = isLogin ? 'Log In' : 'Register';
      authFeedbackEl.textContent = '';

      tabLoginEl.className = isLogin
        ? 'py-1.5 text-sm font-medium rounded-lg bg-blue-600 text-white cursor-pointer'
        : 'py-1.5 text-sm font-medium rounded-lg text-blue-700 hover:bg-blue-100 cursor-pointer';

      tabRegisterEl.className = !isLogin
        ? 'py-1.5 text-sm font-medium rounded-lg bg-blue-600 text-white cursor-pointer'
        : 'py-1.5 text-sm font-medium rounded-lg text-blue-700 hover:bg-blue-100 cursor-pointer';
    }

    function openAuthModal(mode = 'login') {
      setAuthMode(mode);
      authFormEl.reset();
      authModalEl.classList.remove('hidden');
      authNameEl.focus();
    }

    function closeAuthModal() {
      authModalEl.classList.add('hidden');
      authFeedbackEl.textContent = '';
    }

    function setAdminTab(tab) {
      activeAdminTab = tab;
      const isUsers = tab === 'users';
      const isChats = tab === 'chats';
      const isTeach = tab === 'teach';

      adminTabUsersEl.className = isUsers
        ? 'py-1.5 text-xs sm:text-sm font-medium rounded-lg bg-blue-600 text-white cursor-pointer'
        : 'py-1.5 text-xs sm:text-sm font-medium rounded-lg text-blue-700 hover:bg-blue-100 cursor-pointer';

      adminTabChatsEl.className = isChats
        ? 'py-1.5 text-xs sm:text-sm font-medium rounded-lg bg-blue-600 text-white cursor-pointer'
        : 'py-1.5 text-xs sm:text-sm font-medium rounded-lg text-blue-700 hover:bg-blue-100 cursor-pointer';

      adminTabTeachEl.className = isTeach
        ? 'py-1.5 text-xs sm:text-sm font-medium rounded-lg bg-blue-600 text-white cursor-pointer'
        : 'py-1.5 text-xs sm:text-sm font-medium rounded-lg text-blue-700 hover:bg-blue-100 cursor-pointer';

      adminSectionUsersEl.classList.toggle('hidden', !isUsers);
      adminSectionChatsEl.classList.toggle('hidden', !isChats);
      adminSectionTeachEl.classList.toggle('hidden', !isTeach);

      if (isChats) {
        renderAdminChatViewer();
      } else if (isTeach) {
        renderTaughtKnowledgeList();
      }
    }

    function toggleUserAdminRole(targetUsername) {
      if (!currentUser || currentUser.role !== 'admin') return;
      const lowerTarget = targetUsername.toLowerCase();
      if (lowerTarget === ADMIN_USERNAME) return;

      const users = ensureSeededAdmin(loadUsers());
      const updated = users.map((u) => {
        if (u.username.toLowerCase() === lowerTarget) {
          const nextRole = u.role === 'admin' ? 'user' : 'admin';
          if (currentUser && currentUser.username.toLowerCase() === lowerTarget) {
            currentUser = { ...currentUser, role: nextRole };
            writeSessionValue(SESSION_USER_KEY, JSON.stringify(currentUser));
            updateAuthUI();
          }
          return { ...u, role: nextRole };
        }
        return u;
      });

      saveUsers(updated);
      renderAdminModal();
    }

    function renderAdminChatViewer() {
      const users = ensureSeededAdmin(loadUsers());
      const previousSelection = adminChatUserSelectEl.value;

      const options = [
        { value: '__guest__', label: 'Guest Session' },
        ...users.map((u) => ({
          value: u.username,
          label: `${u.username} (${u.role})`
        }))
      ];

      adminChatUserSelectEl.innerHTML = options
        .map((opt) => `<option value="${opt.value.replace(/"/g, '&quot;')}">${opt.label}</option>`)
        .join('');

      if (options.some((opt) => opt.value === previousSelection)) {
        adminChatUserSelectEl.value = previousSelection;
      }

      const selectedKey = adminChatUserSelectEl.value;
      const targetUsername = selectedKey === '__guest__' ? null : selectedKey;
      const chatHistory = loadMessagesForUser(targetUsername);

      if (!chatHistory || chatHistory.length === 0) {
        adminChatTranscriptEl.innerHTML = '<div class="text-xs text-slate-500 text-center py-6">No messages in this conversation yet.</div>';
        return;
      }

      adminChatTranscriptEl.innerHTML = chatHistory
        .map((m) => {
          const isUser = m.sender === 'user';
          const speaker = isUser ? (targetUsername || 'Guest') : 'Bubble AI';
          return `
            <div class="p-2.5 rounded-xl border ${
              isUser
                ? 'bg-blue-600 text-white border-blue-600 ml-6'
                : 'bg-white text-slate-800 border-blue-100 mr-6'
            }">
              <div class="flex items-center justify-between text-[11px] opacity-80 mb-1">
                <span class="font-semibold">${speaker}</span>
                <span>${formatTime(m.timestamp || Date.now())}</span>
              </div>
              <div class="whitespace-pre-wrap break-words">${m.text}</div>
            </div>
          `;
        })
        .join('');
    }

    function renderTaughtKnowledgeList() {
      const lessons = loadTaughtKnowledge();
      if (lessons.length === 0) {
        taughtKnowledgeListEl.innerHTML = '<div class="p-4 text-xs text-slate-500 text-center">No custom lessons or links learned yet.</div>';
        return;
      }

      taughtKnowledgeListEl.innerHTML = lessons
        .map(
          (item, index) => {
            const isLink = Boolean(item.url);
            const heading = isLink
              ? `Link Topic: "${item.trigger || deriveTopicFromUrl(item.url)}"`
              : `Trigger: "${item.trigger}"`;
            const linkLine = isLink
              ? `<div class="text-[11px] text-sky-700 break-all">Source: ${item.url}</div>`
              : '';
            return `
            <div class="p-3 flex items-start justify-between gap-3 text-xs sm:text-sm">
              <div class="space-y-1 min-w-0">
                <div class="font-semibold ${isLink ? 'text-sky-900' : 'text-blue-800'} break-words">${heading}</div>
                ${linkLine}
                <div class="text-slate-700 whitespace-pre-wrap break-words">${item.reply}</div>
              </div>
              <button
                type="button"
                data-delete-lesson="${index}"
                class="px-2.5 py-1 rounded-lg text-xs font-medium text-rose-600 hover:bg-rose-50 border border-rose-200 shrink-0 cursor-pointer"
              >
                Delete
              </button>
            </div>
          `;
          }
        )
        .join('');

      taughtKnowledgeListEl.querySelectorAll('[data-delete-lesson]').forEach((btn) => {
        btn.addEventListener('click', () => {
          const idx = Number(btn.getAttribute('data-delete-lesson'));
          const current = loadTaughtKnowledge();
          current.splice(idx, 1);
          saveTaughtKnowledge(current);
          renderTaughtKnowledgeList();
          renderAdminModal();
        });
      });
    }

    function renderAdminModal() {
      const users = ensureSeededAdmin(loadUsers());
      const adminCount = users.filter((u) => u.role === 'admin').length;
      const lessonsCount = loadTaughtKnowledge().length;

      adminStatsEl.innerHTML = `
        <div class="p-3 rounded-xl bg-blue-50 border border-blue-100">
          <div class="text-xs text-blue-700">Total Accounts</div>
          <div class="text-xl font-bold text-slate-900 mt-0.5">${users.length}</div>
        </div>
        <div class="p-3 rounded-xl bg-sky-50 border border-sky-100">
          <div class="text-xs text-sky-700">Admins</div>
          <div class="text-xl font-bold text-slate-900 mt-0.5">${adminCount}</div>
        </div>
        <div class="p-3 rounded-xl bg-indigo-50 border border-indigo-100">
          <div class="text-xs text-indigo-700">Taught Lessons</div>
          <div class="text-xl font-bold text-slate-900 mt-0.5">${lessonsCount}</div>
        </div>
      `;

      if (users.length === 0) {
        adminUserListEl.innerHTML = '<div class="p-4 text-xs text-slate-500 text-center">No registered accounts yet.</div>';
      } else {
        adminUserListEl.innerHTML = users
          .map((u) => {
            const isPrimaryAdmin = u.username.toLowerCase() === ADMIN_USERNAME;
            const isAdminRole = u.role === 'admin';
            return `
              <div class="px-3.5 py-2.5 flex items-center justify-between gap-2 text-xs sm:text-sm">
                <div class="flex items-center gap-2 min-w-0">
                  <span class="font-medium text-slate-800 truncate">${u.username}</span>
                  <span class="px-2 py-0.5 rounded-full text-xs font-medium ${
                    isAdminRole ? 'bg-blue-600 text-white' : 'bg-blue-100 text-blue-700'
                  }">${u.role}</span>
                </div>
                ${
                  isPrimaryAdmin
                    ? '<span class="text-[11px] text-slate-400 font-medium">Root Admin</span>'
                    : `<button
                        type="button"
                        data-toggle-role="${u.username.replace(/"/g, '&quot;')}"
                        class="px-2.5 py-1 rounded-lg text-xs font-medium border transition cursor-pointer ${
                          isAdminRole
                            ? 'text-slate-700 border-slate-300 hover:bg-slate-100'
                            : 'text-blue-700 border-blue-200 bg-blue-50 hover:bg-blue-100'
                        }"
                      >
                        ${isAdminRole ? 'Demote to User' : 'Promote to Admin'}
                      </button>`
                }
              </div>
            `;
          })
          .join('');

        adminUserListEl.querySelectorAll('[data-toggle-role]').forEach((btn) => {
          btn.addEventListener('click', () => {
            const targetName = btn.getAttribute('data-toggle-role');
            if (targetName) toggleUserAdminRole(targetName);
          });
        });
      }

      if (activeAdminTab === 'chats') {
        renderAdminChatViewer();
      } else if (activeAdminTab === 'teach') {
        renderTaughtKnowledgeList();
      }
    }

    function updateSendButtonState() {
      const trimmed = messageInputEl.value.trim();
      sendBtnEl.disabled = isGenerating || trimmed.length === 0 || messageInputEl.value.length > MAX_CHARS;
    }

    function autoResizeTextarea() {
      messageInputEl.style.height = 'auto';
      messageInputEl.style.height = `${Math.min(messageInputEl.scrollHeight, 144)}px`;

      const len = messageInputEl.value.length;
      charCountEl.textContent = `${len} / ${MAX_CHARS}`;
      charCountEl.classList.toggle('text-rose-500', len > MAX_CHARS);
      charCountEl.classList.toggle('text-slate-400', len <= MAX_CHARS);

      updateSendButtonState();
    }

    function generateReply(userText) {
      const clean = userText.trim();
      const lower = clean.toLowerCase();

      // Check custom knowledge and learned links taught by admins first
      const lessons = loadTaughtKnowledge();
      for (let i = lessons.length - 1; i >= 0; i--) {
        const lesson = lessons[i];
        const trigger = (lesson.trigger || '').trim().toLowerCase();
        const urlLower = (lesson.url || '').trim().toLowerCase();
        const matchesTrigger = trigger && lower.includes(trigger);
        const matchesUrl = urlLower && (lower.includes(urlLower) || (trigger && lower.includes(trigger)));
        if (matchesTrigger || matchesUrl) {
          if (lesson.url) {
            return `From ${lesson.url}: ${lesson.reply}`;
          }
          return lesson.reply;
        }
      }

      if (/^(hi|hello|hey|yo|sup|good morning|good afternoon|good evening)\b/.test(lower)) {
        return `Hello! Great to chat with you. What's on your mind today?`;
      }
      if (lower.includes('how are you')) {
        return `I'm doing great and ready to help! How are you doing today?`;
      }
      if (lower.includes('help') || lower.includes('what can you do')) {
        return `I can help with Math, English, and Science, brainstorm ideas, write or edit text, search the web for answers I don't know yet, or just chat. Try asking a math problem, grammar question, or science topic!`;
      }
      if (lower.includes('joke')) {
        return `Why don't bubbles ever get lonely? Because they always stick together!`;
      }

      // Built-in Math solver & helper
      const mathAnswer = solveMathPrompt(clean, lower);
      if (mathAnswer) {
        return mathAnswer;
      }

      // Built-in English helper (grammar, vocabulary, definitions, writing tips)
      const englishAnswer = answerEnglishPrompt(clean, lower);
      if (englishAnswer) {
        return englishAnswer;
      }

      // Built-in Science explainer
      const scienceAnswer = answerSciencePrompt(clean, lower);
      if (scienceAnswer) {
        return scienceAnswer;
      }

      return null;
    }

    function solveMathPrompt(clean, lower) {
      // Explicit teaching / explanation requests for the four basic operations
      if (/\b(teach|explain|how\s+to\s+do|rules?\s+of|what\s+is)\b.*\b(multyplication|multiplcation|multiplication|multiply|addition|add|subtraction|subtract|division|divide|four\s+operations|basic\s+math)\b/i.test(lower)) {
        const wantsAdd = /\b(addition|add|plus|four\s+operations|basic\s+math)\b/i.test(lower);
        const wantsSub = /\b(subtraction|subtract|minus|four\s+operations|basic\s+math)\b/i.test(lower);
        const wantsMul = /\b(multyplication|multiplcation|multiplication|multiply|times|four\s+operations|basic\s+math)\b/i.test(lower);
        const wantsDiv = /\b(division|divide|four\s+operations|basic\s+math)\b/i.test(lower);

        const sections = [];
        if (wantsAdd) {
          sections.push('• Addition (+): Combines numbers to find the total/sum. Example: 24 + 18 = 42 (20+10 = 30 and 4+8 = 12 → 42).');
        }
        if (wantsSub) {
          sections.push('• Subtraction (−): Finds the difference or how much is left after taking away. Example: 50 − 17 = 33 (50 − 10 = 40, then 40 − 7 = 33).');
        }
        if (wantsMul) {
          sections.push('• Multiplication (×): Repeated addition or scaling groups. Example: 6 × 7 = 42 (six groups of 7: 7 + 7 + 7 + 7 + 7 + 7 = 42).');
        }
        if (wantsDiv) {
          sections.push('• Division (÷): Splits a number into equal groups or finds how many times one number fits into another. Example: 56 ÷ 8 = 7 (since 7 × 8 = 56); 25 ÷ 4 = 6 remainder 1.');
        }

        if (sections.length > 0) {
          return `Math Lesson — Basic Operations:\n${sections.join('\n')}\n\nTry any calculation like "48 + 29", "90 - 34", "12 x 8", or "84 / 7"!`;
        }
      }

      // Handle simple percentage questions like "15% of 200" or "what is 20 percent of 80"
      const pctMatch = lower.match(/(?:what\s+is\s+)?(\d+(?:\.\d+)?)\s*(?:%|percent)\s*(?:of|in)\s*(\d+(?:\.\d+)?)/i);
      if (pctMatch) {
        const pct = parseFloat(pctMatch[1]);
        const base = parseFloat(pctMatch[2]);
        const result = (pct / 100) * base;
        return `Math: ${pct}% of ${base} = ${Number(result.toFixed(6))}\nSteps: (${pct} ÷ 100) × ${base} = ${Number(result.toFixed(6))}`;
      }

      // Handle simple linear equation in x, e.g., "2x + 5 = 15" or "x - 4 = 10"
      const eqMatch = lower.replace(/\s+/g, '').match(/^([+-]?\d*(?:\.\d+)?)x([+-]\d+(?:\.\d+)?)?=([+-]?\d+(?:\.\d+)?)$/);
      if (eqMatch) {
        const aRaw = eqMatch[1];
        const a = aRaw === '' || aRaw === '+' ? 1 : aRaw === '-' ? -1 : parseFloat(aRaw);
        const b = eqMatch[2] ? parseFloat(eqMatch[2]) : 0;
        const c = parseFloat(eqMatch[3]);
        if (!Number.isNaN(a) && !Number.isNaN(b) && !Number.isNaN(c) && a !== 0) {
          const x = (c - b) / a;
          return `Algebra: Solving ${a}x ${b >= 0 ? `+ ${b}` : `- ${Math.abs(b)}`} = ${c}\n• Subtract/add ${b}: ${a}x = ${Number((c - b).toFixed(6))}\n• Divide by ${a}: x = ${Number(x.toFixed(6))}`;
        }
      }

      // Extract arithmetic expression from text if present (addition, subtraction, multiplication, division)
      let exprCandidate = lower
        .replace(/^(?:what\s+is|calculate|compute|solve|math|add|subtract|multiply|divide)\s+/i, '')
        .replace(/\bplus\b|\badd\b|\band\b/gi, '+')
        .replace(/\bminus\b|\bsubtract\b|\bless\b|\btake\s+away\b/gi, '-')
        .replace(/(\d)\s*(?:x|×)\s*(\d)/gi, '$1*$2')
        .replace(/\btimes\b|\bmultiplied\s+by\b|\bmultiply\s+by\b|\b×\b/gi, '*')
        .replace(/\bdivided\s+by\b|\bdivide\s+by\b|\bover\b|\b÷\b/gi, '/')
        .replace(/\^/g, '**')
        .replace(/[=?]+$/g, '')
        .replace(/,/g, '')
        .trim();

      // If a phrase contains numbers and arithmetic operators mixed with words, extract the math span
      if (!/^[0-9+\-*/().\s*]+$/.test(exprCandidate)) {
        const mathSpanMatch = exprCandidate.match(/(-?\d+(?:\.\d+)?(?:\s*[+\-*/]\s*-?\d+(?:\.\d+)?)+)/);
        if (mathSpanMatch) {
          exprCandidate = mathSpanMatch[1];
        }
      }

      const hasOperator = /[+\-*/]/.test(exprCandidate);
      const onlyMathChars = /^[0-9+\-*/().\s*]+$/.test(exprCandidate);
      if (hasOperator && onlyMathChars && /\d/.test(exprCandidate)) {
        try {
          const evaluated = Function(`"use strict"; return (${exprCandidate});`)();
          if (typeof evaluated === 'number' && Number.isFinite(evaluated)) {
            const cleanExpr = exprCandidate.replace(/\*\*/g, '^').replace(/\*/g, '×').replace(/\//g, '÷');
            const rounded = Number(evaluated.toFixed(8));

            // Show remainder detail for clean two-number integer division when applicable
            const divParts = exprCandidate.trim().match(/^([+-]?\d+)\s*\/\s*([+-]?\d+)$/);
            if (divParts) {
              const dividend = parseInt(divParts[1], 10);
              const divisor = parseInt(divParts[2], 10);
              if (divisor === 0) {
                return 'Math (Division): You cannot divide by zero because no number multiplied by 0 gives a non-zero dividend.';
              }
              const quotient = Math.trunc(dividend / divisor);
              const remainder = dividend % divisor;
              if (remainder !== 0) {
                return `Math (Division): ${dividend} ÷ ${divisor} = ${rounded} (or ${quotient} remainder ${Math.abs(remainder)})`;
              }
            }

            return `Math: ${cleanExpr} = ${rounded}`;
          }
        } catch (err) {
          // Fall through to general math tips if syntax is incomplete
        }
      }

      if (/\b(pythagorean|area of a circle|fraction|perimeter|mean|median|mode|prime number)\b/i.test(lower)) {
        if (lower.includes('pythagorean')) {
          return 'Math (Pythagorean Theorem): For a right triangle with legs a and b and hypotenuse c, a² + b² = c². Example: a = 3, b = 4 → c = √(9 + 16) = 5.';
        }
        if (lower.includes('circle')) {
          return 'Math (Circle Formulas): Area = πr² and Circumference = 2πr (where r is the radius and π ≈ 3.14159).';
        }
        if (lower.includes('prime')) {
          return 'Math (Prime Numbers): A prime number is greater than 1 and has only two factors: 1 and itself (e.g., 2, 3, 5, 7, 11, 13).';
        }
        if (lower.includes('mean') || lower.includes('median') || lower.includes('mode')) {
          return 'Math (Averages): Mean is the sum of numbers divided by how many there are; Median is the middle value in sorted order; Mode is the most frequent value.';
        }
        return 'Math Tip: Share your exact numbers or equation (for example, "24 * 18", "15% of 260", or "3x + 6 = 21") and I will solve it step by step!';
      }

      return null;
    }

    function answerEnglishPrompt(clean, lower) {
      // Check for quoted or targeted word definition/grammar help
      const defineMatch = clean.match(/\b(?:define|meaning of|definition of)\s+["']?([a-zA-Z-]+)["']?/i);
      if (defineMatch) {
        const word = defineMatch[1];
        return `English Vocabulary: To understand "${word}", notice its context in a sentence, break down any prefixes/suffixes/root words, and try using it in a sentence of your own. If you'd like a live lookup, I can also search the web for "${word}"!`;
      }

      if (/\b(grammar|punctuation|comma|semicolon|apostrophe|tense|verb|noun|adjective|adverb|essay|paragraph|synonym|antonym|metaphor|simile)\b/i.test(lower)) {
        if (lower.includes('comma')) {
          return 'English Grammar (Commas): Use commas to separate items in a list (apples, bananas, and pears), after introductory phrases, around non-essential details, and before conjunctions (and, but, so) joining two complete sentences.';
        }
        if (lower.includes('apostrophe')) {
          return 'English Grammar (Apostrophes): Use apostrophes for contractions (do not → don\'t) and to show possession (the dog\'s toy, the students\' books). Note: "its" shows possession; "it\'s" means "it is" or "it has".';
        }
        if (lower.includes('tense')) {
          return 'English Grammar (Verb Tenses): Past tense describes completed actions (walked), present tense describes current or habitual actions (walk / walks), and future tense describes upcoming actions (will walk).';
        }
        if (lower.includes('metaphor') || lower.includes('simile')) {
          return 'English Literary Devices: A simile compares two things using "like" or "as" (e.g., "brave as a lion"), while a metaphor states one thing is another directly (e.g., "time is a thief").';
        }
        if (lower.includes('synonym') || lower.includes('antonym')) {
          return 'English Word Relationships: Synonyms are words with similar meanings (e.g., happy and joyful), while antonyms have opposite meanings (e.g., hot and cold).';
        }
        return 'English Help: Paste a sentence you want proofread, ask about grammar/punctuation/tenses, or tell me what topic you are writing about and we can outline or improve it together!';
      }

      return null;
    }

    function answerSciencePrompt(clean, lower) {
      if (lower.includes('photosynthesis')) {
        return 'Science (Photosynthesis): Plants use sunlight, water (H₂O), and carbon dioxide (CO₂) inside chloroplasts to make glucose (sugar for energy) and release oxygen (O₂): 6CO₂ + 6H₂O + light → C₆H₁₂O₆ + 6O₂.';
      }
      if (lower.includes('gravity')) {
        return 'Science (Gravity): Gravity is an attractive force between masses. On Earth, gravity pulls objects downward with an acceleration of about 9.8 m/s², keeping us grounded and keeping the Moon in orbit.';
      }
      if (lower.includes('atom') || lower.includes('proton') || lower.includes('electron') || lower.includes('neutron')) {
        return 'Science (Atoms): An atom is the basic building block of matter. It has a nucleus containing positively charged protons and neutral neutrons, surrounded by negatively charged electrons.';
      }
      if (lower.includes('state of matter') || lower.includes('states of matter') || (lower.includes('solid') && lower.includes('liquid') && lower.includes('gas'))) {
        return 'Science (States of Matter): Common states of matter are solid (fixed shape and volume), liquid (fixed volume, takes container shape), gas (fills container shape and volume), and plasma (ionized high-energy gas).';
      }
      if (lower.includes('solar system') || lower.includes('planet')) {
        return 'Science (Solar System): Our solar system centers on the Sun and includes eight major planets in order from the Sun: Mercury, Venus, Earth, Mars, Jupiter, Saturn, Uranus, and Neptune.';
      }
      if (lower.includes('cell') || lower.includes('dna') || lower.includes('mitosis')) {
        return 'Science (Biology): Cells are the basic units of life; DNA carries genetic instructions, and mitosis is the process where one body cell divides into two genetically identical cells.';
      }
      return null;
    }

    function formatSourcesList(sources) {
      if (!Array.isArray(sources) || sources.length === 0) return '';
      const unique = [];
      const seen = new Set();
      for (const s of sources) {
        const safeUrl = normalizeHttpUrl(s && s.uri);
        if (!safeUrl || seen.has(safeUrl)) continue;
        seen.add(safeUrl);
        unique.push({
          title: (s && s.title ? String(s.title).trim() : '') || new URL(safeUrl).hostname,
          uri: safeUrl
        });
        if (unique.length >= 3) break;
      }
      if (unique.length === 0) return '';
      return `\n\nSources:\n${unique.map((item) => `• ${item.title}: ${item.uri}`).join('\n')}`;
    }

    async function searchGeminiWeb(userText) {
      const apiKey = '';
      const apiUrl = `https://generativelanguage.googleapis.com/v1beta/models/gemini-3-flash-preview:generateContent?key=${apiKey}`;
      const payload = {
        contents: [{ parts: [{ text: userText }] }],
        tools: [{ google_search: {} }],
        systemInstruction: {
          parts: [
            {
              text: 'You are Bubble AI, a helpful, clear, and friendly assistant. Search the web to answer questions accurately and concisely when needed.'
            }
          ]
        }
      };

      const delays = [600, 1200];
      for (let attempt = 0; attempt <= delays.length; attempt++) {
        try {
          const response = await fetch(apiUrl, {
            method: 'POST',
            headers: { 'Content-Type': 'application/json' },
            body: JSON.stringify(payload)
          });
          if (!response.ok) {
            throw new Error(`HTTP ${response.status}`);
          }
          const result = await response.json();
          const candidate = result && result.candidates && result.candidates[0];
          const text = candidate && candidate.content && candidate.content.parts && candidate.content.parts[0]
            ? candidate.content.parts[0].text
            : '';

          if (text && text.trim()) {
            const attributions = candidate.groundingMetadata && candidate.groundingMetadata.groundingAttributions
              ? candidate.groundingMetadata.groundingAttributions
              : [];
            const sources = attributions
              .map((a) => ({
                uri: a && a.web ? a.web.uri : '',
                title: a && a.web ? a.web.title : ''
              }))
              .filter((s) => s.uri);
            return `${text.trim()}${formatSourcesList(sources)}`;
          }
          return null;
        } catch (err) {
          if (attempt < delays.length) {
            await new Promise((r) => setTimeout(r, delays[attempt]));
          } else {
            return null;
          }
        }
      }
      return null;
    }

    async function searchPublicWebFallback(userText) {
      try {
        const controller = new AbortController();
        const timer = setTimeout(() => controller.abort(), 4500);
        const query = encodeURIComponent(userText);
        const res = await fetch(
          `https://api.duckduckgo.com/?q=${query}&format=json&no_html=1&skip_disambig=1`,
          { signal: controller.signal }
        );
        clearTimeout(timer);
        if (!res.ok) return null;
        const data = await res.json();

        if (data && typeof data.AbstractText === 'string' && data.AbstractText.trim()) {
          const sourceUrl = normalizeHttpUrl(data.AbstractURL);
          return sourceUrl
            ? `${data.AbstractText.trim()}\n\nSource: ${data.AbstractURL}`
            : data.AbstractText.trim();
        }

        if (Array.isArray(data && data.RelatedTopics) && data.RelatedTopics.length > 0) {
          const snippets = [];
          for (const topic of data.RelatedTopics) {
            if (topic && typeof topic.Text === 'string' && topic.Text.trim()) {
              snippets.push(`• ${topic.Text.trim()}${topic.FirstURL ? ` (${topic.FirstURL})` : ''}`);
            }
            if (snippets.length >= 3) break;
          }
          if (snippets.length > 0) {
            return `Here is what I found on the web for "${userText}":\n${snippets.join('\n')}`;
          }
        }
        return null;
      } catch (err) {
        return null;
      }
    }

    async function resolveReply(userText) {
      const knownReply = generateReply(userText);
      if (knownReply) {
        return knownReply;
      }

      if (statusTextEl && isGenerating) {
        statusTextEl.innerHTML = '<span class="w-2 h-2 rounded-full bg-sky-500 animate-pulse inline-block"></span> Searching the web...';
      }

      const geminiWebReply = await searchGeminiWeb(userText);
      if (geminiWebReply) {
        return geminiWebReply;
      }

      const publicWebReply = await searchPublicWebFallback(userText);
      if (publicWebReply) {
        return publicWebReply;
      }

      const clean = userText.trim();
      if (clean.endsWith('?')) {
        return `I searched for "${clean}" and didn't find a direct summary right now. Try rephrasing with a few more keywords or teaching me about it in the Admin panel!`;
      }
      return `I looked into "${clean}" across the web but couldn't pull a clear answer right now. Want to try another phrasing or add a link/lesson in the Admin panel?`;
    }

    async function handleSendMessage(rawText) {
      const text = rawText.trim();
      if (!text || text.length > MAX_CHARS || isGenerating) return;

      appendMessage({
        id: `user-${Date.now()}-${Math.random().toString(36).slice(2, 7)}`,
        sender: 'user',
        text,
        timestamp: Date.now()
      });

      messageInputEl.value = '';
      autoResizeTextarea();
      setTyping(true);

      const replyText = await resolveReply(text);
      setTyping(false);

      appendMessage({
        id: `ai-${Date.now()}-${Math.random().toString(36).slice(2, 7)}`,
        sender: 'ai',
        text: replyText,
        timestamp: Date.now()
      });
    }

    chatFormEl.addEventListener('submit', (e) => {
      e.preventDefault();
      handleSendMessage(messageInputEl.value);
    });

    messageInputEl.addEventListener('input', autoResizeTextarea);

    messageInputEl.addEventListener('keydown', (e) => {
      if (e.key === 'Enter' && !e.shiftKey) {
        e.preventDefault();
        handleSendMessage(messageInputEl.value);
      }
    });

    resetBtnEl.addEventListener('click', () => {
      if (isGenerating) return;
      messages = [{ ...WELCOME_MESSAGE, timestamp: Date.now() }];
      removeSessionValue(getChatStorageKey());
      renderMessages();
      messageInputEl.focus();
    });

    authOpenBtnEl.addEventListener('click', () => openAuthModal('login'));
    authCloseBtnEl.addEventListener('click', closeAuthModal);
    tabLoginEl.addEventListener('click', () => setAuthMode('login'));
    tabRegisterEl.addEventListener('click', () => setAuthMode('register'));

    authModalEl.addEventListener('click', (e) => {
      if (e.target === authModalEl) closeAuthModal();
    });

    authFormEl.addEventListener('submit', (e) => {
      e.preventDefault();
      const username = authNameEl.value.trim();
      const password = authPasswordEl.value;
      if (!username || !password) return;

      const users = ensureSeededAdmin(loadUsers());
      const normalized = username.toLowerCase();

      if (authMode === 'register') {
        const exists = users.some((u) => u.username.toLowerCase() === normalized);
        if (exists) {
          authFeedbackEl.textContent = 'That username is already registered. Try logging in.';
          return;
        }
        const assignedRole = normalized === ADMIN_USERNAME && password === ADMIN_PASSWORD ? 'admin' : 'user';
        const newUser = {
          username,
          password,
          role: assignedRole
        };
        users.push(newUser);
        saveUsers(users);
        currentUser = { username: newUser.username, role: newUser.role };
        writeSessionValue(SESSION_USER_KEY, JSON.stringify(currentUser));
        messages = loadMessages();
        updateAuthUI();
        renderMessages();
        closeAuthModal();
        return;
      }

      // Login mode
      const matched = users.find((u) => u.username.toLowerCase() === normalized);
      if (matched) {
        if (matched.password !== password) {
          authFeedbackEl.textContent = 'Incorrect password.';
          return;
        }
        const effectiveRole = normalized === ADMIN_USERNAME && password === ADMIN_PASSWORD ? 'admin' : matched.role;
        currentUser = { username: matched.username, role: effectiveRole };
      } else if (normalized === ADMIN_USERNAME && password === ADMIN_PASSWORD) {
        const adminAccount = { username: ADMIN_USERNAME, password: ADMIN_PASSWORD, role: 'admin' };
        users.unshift(adminAccount);
        saveUsers(users);
        currentUser = { username: adminAccount.username, role: 'admin' };
      } else {
        authFeedbackEl.textContent = 'Account not found. Switch to Register to create one.';
        return;
      }

      writeSessionValue(SESSION_USER_KEY, JSON.stringify(currentUser));
      messages = loadMessages();
      updateAuthUI();
      renderMessages();
      closeAuthModal();
    });

    logoutBtnEl.addEventListener('click', () => {
      currentUser = null;
      removeSessionValue(SESSION_USER_KEY);
      messages = loadMessages();
      updateAuthUI();
      renderMessages();
    });

    adminTabUsersEl.addEventListener('click', () => setAdminTab('users'));
    adminTabChatsEl.addEventListener('click', () => setAdminTab('chats'));
    adminTabTeachEl.addEventListener('click', () => setAdminTab('teach'));

    adminChatUserSelectEl.addEventListener('change', () => {
      renderAdminChatViewer();
    });

    teachAiFormEl.addEventListener('submit', (e) => {
      e.preventDefault();
      if (!currentUser || currentUser.role !== 'admin') return;
      const trigger = teachTriggerInputEl.value.trim();
      const reply = teachResponseInputEl.value.trim();
      if (!trigger || !reply) return;

      const lessons = loadTaughtKnowledge();
      lessons.push({
        trigger,
        reply,
        createdAt: Date.now()
      });
      saveTaughtKnowledge(lessons);

      teachTriggerInputEl.value = '';
      teachResponseInputEl.value = '';
      teachFeedbackEl.textContent = 'Lesson saved!';
      setTimeout(() => {
        teachFeedbackEl.textContent = '';
      }, 2500);

      renderTaughtKnowledgeList();
      renderAdminModal();
    });

    teachLinkFormEl.addEventListener('submit', async (e) => {
      e.preventDefault();
      if (!currentUser || currentUser.role !== 'admin') return;

      const normalizedUrl = normalizeHttpUrl(teachLinkUrlInputEl.value);
      if (!normalizedUrl) {
        teachLinkFeedbackEl.className = 'text-xs text-rose-600 font-medium';
        teachLinkFeedbackEl.textContent = 'Please enter a valid http:// or https:// link.';
        return;
      }

      teachLinkSubmitBtnEl.disabled = true;
      teachLinkFeedbackEl.className = 'text-xs text-sky-800 font-medium';
      teachLinkFeedbackEl.textContent = 'Reading link...';

      const fetched = await fetchLinkContent(normalizedUrl);
      const customTopic = teachLinkTopicInputEl.value.trim();
      const customSummary = teachLinkSummaryInputEl.value.trim();

      const topic = customTopic || fetched.title || deriveTopicFromUrl(normalizedUrl);
      const combinedNotes = [
        customSummary,
        fetched.excerpt ? `Extracted info: ${fetched.excerpt}` : ''
      ]
        .filter(Boolean)
        .join(' — ');

      const reply = combinedNotes
        ? `${combinedNotes} (Learned from ${normalizedUrl})`
        : `I saved and learned from the link ${normalizedUrl} under topic "${topic}".`;

      const lessons = loadTaughtKnowledge();
      lessons.push({
        trigger: topic,
        url: normalizedUrl,
        reply,
        createdAt: Date.now()
      });
      saveTaughtKnowledge(lessons);

      teachLinkUrlInputEl.value = '';
      teachLinkTopicInputEl.value = '';
      teachLinkSummaryInputEl.value = '';
      teachLinkSubmitBtnEl.disabled = false;
      teachLinkFeedbackEl.className = 'text-xs text-emerald-700 font-medium';
      teachLinkFeedbackEl.textContent = fetched.excerpt
        ? 'Learned from link & extracted page text!'
        : 'Saved link knowledge!';

      setTimeout(() => {
        teachLinkFeedbackEl.textContent = '';
      }, 3000);

      renderTaughtKnowledgeList();
      renderAdminModal();
    });

    adminBtnEl.addEventListener('click', () => {
      if (!currentUser || currentUser.role !== 'admin') return;
      setAdminTab(activeAdminTab);
      renderAdminModal();
      adminModalEl.classList.remove('hidden');
    });

    adminCloseBtnEl.addEventListener('click', () => {
      adminModalEl.classList.add('hidden');
    });

    adminModalEl.addEventListener('click', (e) => {
      if (e.target === adminModalEl) adminModalEl.classList.add('hidden');
    });

    // Initialize app
    ensureSeededAdmin(loadUsers());
    try {
      const savedSession = readSessionValue(SESSION_USER_KEY);
      if (savedSession) {
        const parsedSession = JSON.parse(savedSession);
        if (parsedSession && typeof parsedSession.username === 'string') {
          currentUser = {
            username: parsedSession.username,
            role: parsedSession.role === 'admin' ? 'admin' : 'user'
          };
        }
      }
    } catch (err) {
      currentUser = null;
    }

    updateAuthUI();
    messages = loadMessages();
    renderMessages();
    autoResizeTextarea();
  </script>
</body>
</html>

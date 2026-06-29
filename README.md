<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>Searchly</title>
  <style>
    * { margin: 0; padding: 0; box-sizing: border-box; }

    :root {
      --blue: #4285F4;
      --red: #EA4335;
      --yellow: #FBBC05;
      --green: #34A853;
      --gray-text: #5f6368;
      --border: #dfe1e5;
      --hover-bg: #f8f9fa;
      --white: #ffffff;
    }

    body {
      font-family: arial, sans-serif;
      background: var(--white);
      color: #202124;
      min-height: 100vh;
      display: flex;
      flex-direction: column;
    }

    /* ── TOP NAV ── */
    header {
      display: flex;
      justify-content: flex-end;
      align-items: center;
      padding: 12px 20px;
      gap: 14px;
    }

    header a {
      text-decoration: none;
      color: #202124;
      font-size: 13px;
    }

    header a:hover { text-decoration: underline; }

    .sign-in-btn {
      background: var(--blue);
      color: var(--white) !important;
      padding: 9px 22px;
      border-radius: 4px;
      font-weight: 600;
      font-size: 14px !important;
      transition: background 0.15s;
    }

    .sign-in-btn:hover {
      background: #3367d6;
      text-decoration: none !important;
      box-shadow: 0 1px 3px rgba(0,0,0,.2);
    }

    /* ── MAIN ── */
    main {
      flex: 1;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      padding-bottom: 120px;
    }

    /* ── LOGO ── */
    .logo {
      font-size: 76px;
      font-weight: 400;
      letter-spacing: -2px;
      margin-bottom: 28px;
      user-select: none;
    }

    .logo span:nth-child(1) { color: var(--blue); }
    .logo span:nth-child(2) { color: var(--red); }
    .logo span:nth-child(3) { color: var(--yellow); }
    .logo span:nth-child(4) { color: var(--blue); }
    .logo span:nth-child(5) { color: var(--green); }
    .logo span:nth-child(6) { color: var(--red); }
    .logo span:nth-child(7) { color: var(--blue); }
    .logo span:nth-child(8) { color: var(--yellow); }

    /* ── SEARCH BOX ── */
    .search-wrapper {
      width: 100%;
      max-width: 584px;
      position: relative;
    }

    .search-box {
      display: flex;
      align-items: center;
      border: 1px solid var(--border);
      border-radius: 24px;
      padding: 10px 16px;
      gap: 10px;
      background: var(--white);
      box-shadow: none;
      transition: box-shadow 0.2s, border-color 0.2s;
    }

    .search-box:hover,
    .search-box:focus-within {
      box-shadow: 0 2px 8px rgba(0,0,0,.15);
      border-color: transparent;
    }

    .search-icon {
      flex-shrink: 0;
      color: #9aa0a6;
    }

    .search-input {
      flex: 1;
      border: none;
      outline: none;
      font-size: 16px;
      color: #202124;
      background: transparent;
    }

    .voice-btn, .camera-btn {
      background: none;
      border: none;
      cursor: pointer;
      padding: 4px;
      display: flex;
      align-items: center;
      color: #4285f4;
      transition: opacity .15s;
    }

    .voice-btn:hover, .camera-btn:hover { opacity: .75; }

    .divider {
      width: 1px;
      height: 24px;
      background: var(--border);
    }

    /* ── BUTTONS ── */
    .search-buttons {
      display: flex;
      justify-content: center;
      gap: 10px;
      margin-top: 26px;
    }

    .search-buttons button {
      background: var(--hover-bg);
      border: 1px solid var(--hover-bg);
      color: #3c4043;
      font-size: 14px;
      padding: 10px 18px;
      border-radius: 4px;
      cursor: pointer;
      transition: box-shadow .15s, border-color .15s;
    }

    .search-buttons button:hover {
      box-shadow: 0 1px 3px rgba(0,0,0,.18);
      border-color: #dadce0;
    }

    /* ── LANGUAGES ── */
    .language-line {
      margin-top: 28px;
      font-size: 13px;
      color: var(--gray-text);
    }

    .language-line a {
      color: var(--blue);
      text-decoration: none;
      margin-left: 5px;
    }

    .language-line a:hover { text-decoration: underline; }

    /* ── FOOTER ── */
    footer {
      background: var(--hover-bg);
      border-top: 1px solid var(--border);
    }

    .footer-country {
      padding: 14px 24px;
      font-size: 15px;
      color: var(--gray-text);
      border-bottom: 1px solid var(--border);
    }

    .footer-links {
      display: flex;
      justify-content: space-between;
      padding: 14px 24px;
      flex-wrap: wrap;
      gap: 8px;
    }

    .footer-links div {
      display: flex;
      gap: 20px;
    }

    .footer-links a {
      text-decoration: none;
      color: var(--gray-text);
      font-size: 13px;
    }

    .footer-links a:hover { text-decoration: underline; }

    /* ── SUGGESTIONS DROPDOWN ── */
    .suggestions {
      position: absolute;
      top: calc(100% + 4px);
      left: 0;
      right: 0;
      background: var(--white);
      border: 1px solid var(--border);
      border-radius: 0 0 24px 24px;
      box-shadow: 0 4px 12px rgba(0,0,0,.15);
      overflow: hidden;
      display: none;
      z-index: 100;
    }

    .suggestions.show { display: block; }

    .suggestion-item {
      display: flex;
      align-items: center;
      gap: 14px;
      padding: 10px 18px;
      cursor: pointer;
      font-size: 14px;
      color: #202124;
    }

    .suggestion-item:hover { background: var(--hover-bg); }

    .suggestion-item svg { color: #9aa0a6; flex-shrink: 0; }
  </style>
</head>
<body>

  <!-- HEADER -->
  <header>
    <a href="#">About</a>
    <a href="#">Store</a>
    <a href="#">Gmail</a>
    <a href="#">Images</a>
    <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="#5f6368" style="cursor:pointer">
      <path d="M6 8a2 2 0 1 1 0-4 2 2 0 0 1 0 4zm6 0a2 2 0 1 1 0-4 2 2 0 0 1 0 4zm6 0a2 2 0 1 1 0-4 2 2 0 0 1 0 4zM6 14a2 2 0 1 1 0-4 2 2 0 0 1 0 4zm6 0a2 2 0 1 1 0-4 2 2 0 0 1 0 4zm6 0a2 2 0 1 1 0-4 2 2 0 0 1 0 4zM6 20a2 2 0 1 1 0-4 2 2 0 0 1 0 4zm6 0a2 2 0 1 1 0-4 2 2 0 0 1 0 4zm6 0a2 2 0 1 1 0-4 2 2 0 0 1 0 4z"/>
    </svg>
    <a href="#" class="sign-in-btn">Sign in</a>
  </header>

  <!-- MAIN -->
  <main>
    <!-- Logo -->
    <div class="logo" aria-label="Searchly">
      <span>S</span><span>e</span><span>a</span><span>r</span><span>c</span><span>h</span><span>l</span><span>y</span>
    </div>

    <!-- Search -->
    <div class="search-wrapper">
      <div class="search-box" id="searchBox">
        <!-- Search icon -->
        <svg class="search-icon" xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
          <circle cx="11" cy="11" r="8"/><line x1="21" y1="21" x2="16.65" y2="16.65"/>
        </svg>

        <input
          type="text"
          class="search-input"
          id="searchInput"
          autocomplete="off"
          placeholder=""
          aria-label="Search"
        />

        <!-- Voice -->
        <button class="voice-btn" title="Search by voice" aria-label="Voice search">
          <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="currentColor">
            <path d="M12 1a4 4 0 0 1 4 4v6a4 4 0 0 1-8 0V5a4 4 0 0 1 4-4zm0 2a2 2 0 0 0-2 2v6a2 2 0 0 0 4 0V5a2 2 0 0 0-2-2zm7 9a1 1 0 0 1 1 1 8 8 0 0 1-7 7.94V23h-2v-2.06A8 8 0 0 1 4 13a1 1 0 1 1 2 0 6 6 0 0 0 12 0 1 1 0 0 1 1-1z"/>
          </svg>
        </button>

        <div class="divider"></div>

        <!-- Camera -->
        <button class="camera-btn" title="Search by image" aria-label="Image search">
          <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="currentColor">
            <path d="M9 3L7.17 5H4a2 2 0 0 0-2 2v12a2 2 0 0 0 2 2h16a2 2 0 0 0 2-2V7a2 2 0 0 0-2-2h-3.17L15 3H9zm3 15a5 5 0 1 1 0-10 5 5 0 0 1 0 10zm0-8a3 3 0 1 0 0 6 3 3 0 0 0 0-6z"/>
          </svg>
        </button>
      </div>

      <!-- Suggestions -->
      <div class="suggestions" id="suggestions"></div>
    </div>

    <!-- Buttons -->
    <div class="search-buttons">
      <button onclick="doSearch()">Searchly Search</button>
      <button onclick="feelingLucky()">I'm Feeling Lucky</button>
    </div>

    <!-- Language -->
    <p class="language-line">
      Searchly offered in:
      <a href="#">اردو</a>
      <a href="#">हिन्दी</a>
      <a href="#">বাংলা</a>
    </p>
  </main>

  <!-- FOOTER -->
  <footer>
    <div class="footer-country">Pakistan</div>
    <div class="footer-links">
      <div>
        <a href="#">Advertising</a>
        <a href="#">Business</a>
        <a href="#">How Search works</a>
      </div>
      <div>
        <a href="#">Privacy</a>
        <a href="#">Terms</a>
        <a href="#">Settings</a>
      </div>
    </div>
  </footer>

  <script>
    const input = document.getElementById('searchInput');
    const suggestionsEl = document.getElementById('suggestions');
    const box = document.getElementById('searchBox');

    const sampleSuggestions = [
      'how to learn programming',
      'weather today',
      'best movies 2025',
      'translate english to urdu',
      'news today Pakistan',
      'python tutorial for beginners',
      'google maps',
      'youtube',
    ];

    input.addEventListener('input', () => {
      const q = input.value.trim().toLowerCase();
      if (!q) { hideSuggestions(); return; }

      const matches = sampleSuggestions
        .filter(s => s.includes(q))
        .concat(q ? [q] : [])
        .slice(0, 8);

      if (matches.length === 0) { hideSuggestions(); return; }

      suggestionsEl.innerHTML = matches.map(s => `
        <div class="suggestion-item" onclick="selectSuggestion('${s.replace(/'/g,"\\'")}')">
          <svg xmlns="http://www.w3.org/2000/svg" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
            <circle cx="11" cy="11" r="8"/><line x1="21" y1="21" x2="16.65" y2="16.65"/>
          </svg>
          ${s}
        </div>
      `).join('');

      suggestionsEl.classList.add('show');
      box.style.borderRadius = '24px 24px 0 0';
    });

    function hideSuggestions() {
      suggestionsEl.classList.remove('show');
      box.style.borderRadius = '24px';
    }

    function selectSuggestion(text) {
      input.value = text;
      hideSuggestions();
      doSearch();
    }

    function doSearch() {
      const q = input.value.trim();
      if (q) window.open(`https://www.google.com/search?q=${encodeURIComponent(q)}`, '_blank');
    }

    function feelingLucky() {
      const q = input.value.trim();
      if (q) window.open(`https://www.google.com/search?q=${encodeURIComponent(q)}&btnI=1`, '_blank');
      else window.open('https://www.google.com', '_blank');
    }

    input.addEventListener('keydown', e => {
      if (e.key === 'Enter') { hideSuggestions(); doSearch(); }
      if (e.key === 'Escape') hideSuggestions();
    });

    document.addEventListener('click', e => {
      if (!box.contains(e.target)) hideSuggestions();
    });
  </script>
</body>
</html>

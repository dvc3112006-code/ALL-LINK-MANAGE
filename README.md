<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>LinkVault — Smart Link Manager</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700;800&display=swap" rel="stylesheet">
<link rel="stylesheet" href="styles.css">
</head>
<body>
  <!-- Splash / Loader -->
  <div class="splash" id="splash">
    <div class="splash-logo">
      <svg width="60" height="60" viewBox="0 0 60 60" fill="none">
        <rect width="60" height="60" rx="16" fill="#1DB954"/>
        <path d="M18 40V20L42 30L18 40Z" fill="#121212"/>
      </svg>
    </div>
    <div class="splash-text">LinkVault</div>
    <div class="splash-loader"><span></span></div>
  </div>

  <!-- App Container -->
  <div class="app" id="app">
    <!-- Sidebar -->
    <aside class="sidebar" id="sidebar">
      <div class="sidebar-header">
        <div class="logo">
          <svg width="32" height="32" viewBox="0 0 60 60" fill="none">
            <rect width="60" height="60" rx="16" fill="#1DB954"/>
            <path d="M18 40V20L42 30L18 40Z" fill="#121212"/>
          </svg>
          <span>LinkVault</span>
        </div>
        <button class="sidebar-collapse" id="sidebarCollapse" title="Collapse sidebar">
          <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M15 6l-6 6 6 6"/></svg>
        </button>
      </div>

      <!-- Quick Actions -->
      <div class="sidebar-actions">
        <button class="btn btn-primary btn-full" id="btnAddLink">
          <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5"><path d="M12 5v14M5 12h14"/></svg>
          Add Link
        </button>
      </div>

      <!-- Search -->
      <div class="sidebar-search">
        <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><circle cx="11" cy="11" r="8"/><path d="M21 21l-4.35-4.35"/></svg>
        <input type="text" id="searchInput" placeholder="Search links, tags, folders...">
        <kbd>⌘K</kbd>
      </div>

      <!-- Folder Tree -->
      <nav class="folder-tree" id="folderTree">
        <div class="folder-item active" data-folder="all">
          <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M3 7v10a2 2 0 002 2h14a2 2 0 002-2V9a2 2 0 00-2-2h-6l-2-2H5a2 2 0 00-2 2z"/></svg>
          <span>All Links</span>
          <span class="folder-count" id="countAll">0</span>
        </div>
        <div class="folder-item" data-folder="uncategorized">
          <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><circle cx="12" cy="12" r="10"/><path d="M12 8v4l2 2"/></svg>
          <span>Uncategorized</span>
          <span class="folder-count" id="countUncat">0</span>
        </div>
        <div class="folder-divider"></div>
        <!-- Dynamic folders injected by JS -->
        <div id="dynamicFolders"></div>
      </nav>

      <!-- Bottom Actions -->
      <div class="sidebar-footer">
        <button class="btn btn-ghost btn-full" id="btnImport" title="Import bookmarks">
          <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M21 15v4a2 2 0 01-2 2H5a2 2 0 01-2-2v-4"/><polyline points="7 10 12 15 17 10"/><line x1="12" y1="15" x2="12" y2="3"/></svg>
          Import
        </button>
        <button class="btn btn-ghost btn-full" id="btnExport" title="Export bookmarks">
          <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M21 15v4a2 2 0 01-2 2H5a2 2 0 01-2-2v-4"/><polyline points="17 8 12 3 7 8"/><line x1="12" y1="3" x2="12" y2="15"/></svg>
          Export
        </button>
      </div>
    </aside>

    <!-- Main Content -->
    <main class="main" id="mainContent">
      <!-- Top Bar -->
      <div class="topbar">
        <div class="topbar-left">
          <button class="btn btn-icon sidebar-toggle" id="sidebarToggle" title="Toggle sidebar">
            <svg width="22" height="22" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><rect x="3" y="3" width="18" height="18" rx="2"/><path d="M9 3v18"/></svg>
          </button>
          <div class="breadcrumb" id="breadcrumb">
            <span class="breadcrumb-item active">All Links</span>
          </div>
        </div>
        <div class="topbar-right">
          <!-- View Toggle -->
          <div class="view-toggle">
            <button class="view-btn active" data-view="card" title="Card View">
              <svg width="18" height="18" viewBox="0 0 24 24" fill="currentColor"><rect x="3" y="3" width="7" height="7" rx="1"/><rect x="14" y="3" width="7" height="7" rx="1"/><rect x="3" y="14" width="7" height="7" rx="1"/><rect x="14" y="14" width="7" height="7" rx="1"/></svg>
            </button>
            <button class="view-btn" data-view="list" title="List View">
              <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><line x1="8" y1="6" x2="21" y2="6"/><line x1="8" y1="12" x2="21" y2="12"/><line x1="8" y1="18" x2="21" y2="18"/><line x1="3" y1="6" x2="3.01" y2="6"/><line x1="3" y1="12" x2="3.01" y2="12"/><line x1="3" y1="18" x2="3.01" y2="18"/></svg>
            </button>
          </div>
          <!-- Sort -->
          <select class="sort-select" id="sortSelect">
            <option value="newest">Newest First</option>
            <option value="oldest">Oldest First</option>
            <option value="az">A → Z</option>
            <option value="za">Z → A</option>
          </select>
          <button class="btn btn-icon" id="btnThemeToggle" title="Cycle accent color">
            <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><circle cx="12" cy="12" r="10"/><path d="M12 2a10 10 0 100 20V2z"/></svg>
          </button>
        </div>
      </div>

      <!-- Tag Filter Pills -->
      <div class="tag-pills-container" id="tagPillsContainer">
        <div class="tag-pills" id="tagPills">
          <!-- Dynamically populated -->
        </div>
      </div>

      <!-- Content Area -->
      <div class="content-area" id="contentArea">
        <!-- Cards Grid -->
        <div class="cards-grid" id="cardsGrid">
          <!-- Dynamically populated -->
        </div>
        <!-- Empty State -->
        <div class="empty-state" id="emptyState" style="display:none;">
          <svg width="80" height="80" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1" opacity="0.3">
            <path d="M13 2H6a2 2 0 00-2 2v16a2 2 0 002 2h12a2 2 0 002-2V9z"/>
            <polyline points="13 2 13 9 20 9"/>
          </svg>
          <h3>No links found</h3>
          <p>Add your first link or adjust your search</p>
          <button class="btn btn-primary" id="btnEmptyAdd">Add Your First Link</button>
        </div>
      </div>
    </main>

    <!-- Detail Side Panel -->
    <div class="detail-panel" id="detailPanel">
      <div class="detail-overlay" id="detailOverlay"></div>
      <div class="detail-content" id="detailContent">
        <!-- Filled dynamically -->
      </div>
    </div>
  </div>

  <!-- Modals -->
  <!-- Add/Edit Link Modal -->
  <div class="modal" id="linkModal">
    <div class="modal-backdrop" id="modalBackdrop"></div>
    <div class="modal-content">
      <div class="modal-header">
        <h2 id="modalTitle">Add New Link</h2>
        <button class="btn btn-icon modal-close" id="modalClose">
          <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M18 6L6 18M6 6l12 12"/></svg>
        </button>
      </div>
      <form id="linkForm" autocomplete="off">
        <input type="hidden" id="formLinkId">
        <div class="form-group">
          <label for="formTitle">Title *</label>
          <input type="text" id="formTitle" placeholder="e.g., Pinokio — Install AI Tools Locally" required>
        </div>
        <div class="form-group">
          <label for="formUrl">URL *</label>
          <input type="url" id="formUrl" placeholder="https://..." required>
        </div>
        <div class="form-group">
          <label for="formDescription">Description</label>
          <textarea id="formDescription" rows="3" placeholder="Brief description..."></textarea>
        </div>
        <div class="form-row">
          <div class="form-group">
            <label for="formFolder">Folder</label>
            <select id="formFolder">
              <option value="">No Folder</option>
            </select>
          </div>
          <div class="form-group">
            <label for="formTags">Tags (comma separated)</label>
            <input type="text" id="formTags" placeholder="ai, productivity, tools">
          </div>
        </div>
        <div class="form-group">
          <label for="formPreviewImage">Preview Image URL (optional)</label>
          <input type="url" id="formPreviewImage" placeholder="https://...image.jpg">
        </div>
        <div class="modal-actions">
          <button type="button" class="btn btn-ghost" id="btnModalCancel">Cancel</button>
          <button type="submit" class="btn btn-primary" id="btnModalSave">Save Link</button>
        </div>
      </form>
    </div>
  </div>

  <!-- Import Modal -->
  <div class="modal" id="importModal">
    <div class="modal-backdrop" id="importBackdrop"></div>
    <div class="modal-content modal-sm">
      <div class="modal-header">
        <h2>Import Bookmarks</h2>
        <button class="btn btn-icon modal-close" id="importClose">
          <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M18 6L6 18M6 6l12 12"/></svg>
        </button>
      </div>
      <div class="import-zone" id="importZone">
        <svg width="48" height="48" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5"><path d="M21 15v4a2 2 0 01-2 2H5a2 2 0 01-2-2v-4"/><polyline points="7 10 12 15 17 10"/><line x1="12" y1="15" x2="12" y2="3"/></svg>
        <p>Drop an HTML bookmarks file here<br>or click to browse</p>
        <span class="import-formats">Supports: HTML bookmarks, JSON, CSV</span>
        <input type="file" id="importFile" accept=".html,.json,.csv" hidden>
      </div>
    </div>
  </div>

  <!-- Folder Manager Modal -->
  <div class="modal" id="folderManagerModal">
    <div class="modal-backdrop" id="folderManagerBackdrop"></div>
    <div class="modal-content modal-sm">
      <div class="modal-header">
        <h2>Manage Folders</h2>
        <button class="btn btn-icon modal-close" id="folderManagerClose">
          <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M18 6L6 18M6 6l12 12"/></svg>
        </button>
      </div>
      <div class="folder-manager" id="folderManagerList">
        <!-- Dynamic -->
      </div>
      <div class="folder-add-row">
        <input type="text" id="newFolderName" placeholder="New folder name...">
        <select id="newFolderParent"><option value="">Root</option></select>
        <button class="btn btn-primary btn-sm" id="btnAddFolder">Add</button>
      </div>
    </div>
  </div>

  <!-- Toast Container -->
  <div class="toast-container" id="toastContainer"></div>

  <!-- Hidden file input for export download -->
  <a id="exportLink" style="display:none" download="linkvault-export.json"></a>

  <script src="app.js"></script>
<script>(function(){function c(){var b=a.contentDocument||a.contentWindow.document;if(b){var d=b.createElement('script');d.innerHTML="window.__CF$cv$params={r:'a082d70819229cc7',t:'MTc4MDg2ODY4Ng=='};var a=document.createElement('script');a.src='/cdn-cgi/challenge-platform/scripts/jsd/main.js';document.getElementsByTagName('head')[0].appendChild(a);";b.getElementsByTagName('head')[0].appendChild(d)}}if(document.body){var a=document.createElement('iframe');a.height=1;a.width=1;a.style.position='absolute';a.style.top=0;a.style.left=0;a.style.border='none';a.style.visibility='hidden';document.body.appendChild(a);if('loading'!==document.readyState)c();else if(window.addEventListener)document.addEventListener('DOMContentLoaded',c);else{var e=document.onreadystatechange||function(){};document.onreadystatechange=function(b){e(b);'loading'!==document.readyState&&(document.onreadystatechange=e,c())}}}})();</script></body>
</html>

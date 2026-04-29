<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Jade Clinics — Internal Operations Portal</title>
<link href="https://fonts.googleapis.com/css2?family=DM+Sans:ital,wght@0,300;0,400;0,500;0,600;1,400&family=DM+Serif+Display&display=swap" rel="stylesheet">
<style>
*,*::before,*::after{box-sizing:border-box;margin:0;padding:0;}
:root{
  --jade:#2D6A4F;--jade-dark:#1B4332;--jade-light:#D8F3DC;--jade-mid:#52B788;--jade-xlight:#f0faf3;
  --bg:#f2f4f1;--surface:#fff;--border:rgba(0,0,0,0.09);--border2:rgba(0,0,0,0.14);
  --t1:#1a1e1a;--t2:#445044;--t3:#8a9688;
  --blue-bg:#EBF4FB;--blue-t:#0C447C;
  --amber-bg:#FEF3DC;--amber-t:#7A4A00;
  --purple-bg:#EEF0FD;--purple-t:#3C3489;
  --coral-bg:#FAECE7;--coral-t:#7A2E18;
  --green-bg:#EAFAF0;--green-t:#1B5E38;
  --pink-bg:#FDF0F5;--pink-t:#72243E;
  --red-bg:#FCEBEB;--red-t:#7A1212;
  --gray-bg:#F2F2F0;--gray-t:#3A3A38;
}
body{font-family:'DM Sans',sans-serif;background:var(--bg);color:var(--t1);min-height:100vh;}

/* ── TOPBAR ── */
.topbar{background:var(--jade-dark);padding:10px 24px;display:flex;align-items:center;justify-content:space-between;position:sticky;top:0;z-index:50;}
.brand{color:#fff;font-size:16px;font-weight:600;display:flex;align-items:center;gap:8px;}
.brand-pill{background:rgba(255,255,255,0.15);border-radius:4px;padding:2px 7px;font-size:10px;font-weight:600;letter-spacing:.5px;text-transform:uppercase;}
.tright{display:flex;align-items:center;gap:12px;}
.tlink{color:rgba(255,255,255,.6);font-size:11.5px;text-decoration:none;cursor:pointer;border:none;background:none;font-family:inherit;}
.tlink:hover{color:#fff;}
#clock{color:rgba(255,255,255,.45);font-size:11px;}
.admin-toggle{display:flex;align-items:center;gap:6px;cursor:pointer;background:rgba(255,255,255,.12);border:1px solid rgba(255,255,255,.2);border-radius:6px;padding:4px 10px;color:#fff;font-size:11.5px;font-family:'DM Sans',sans-serif;transition:all .15s;}
.admin-toggle:hover{background:rgba(255,255,255,.2);}
.admin-toggle.on{background:rgba(255,200,0,.18);border-color:rgba(255,200,0,.4);color:#FFE066;}

/* ── NAV TABS ── */
.nav{background:var(--surface);border-bottom:1px solid var(--border);padding:0 24px;display:flex;gap:0;overflow-x:auto;scrollbar-width:none;}
.nav::-webkit-scrollbar{display:none;}
.ntab{padding:12px 16px;font-size:12.5px;font-weight:500;border:none;background:none;cursor:pointer;color:var(--t2);border-bottom:2.5px solid transparent;white-space:nowrap;transition:all .15s;display:flex;align-items:center;gap:6px;}
.ntab:hover{color:var(--jade);}
.ntab.active{color:var(--jade);border-bottom-color:var(--jade);}
.nbadge{background:var(--jade-light);color:var(--jade-dark);border-radius:20px;padding:1px 7px;font-size:10px;font-weight:600;}

/* ── PAGE SECTIONS ── */
.page{display:none;}
.page.active{display:block;}

/* ── HERO SEARCH ── */
.hero{background:linear-gradient(150deg,var(--jade-dark),var(--jade));padding:32px 24px 44px;text-align:center;}
.hero h1{color:#fff;font-family:'DM Serif Display',serif;font-size:26px;font-weight:400;margin-bottom:4px;}
.hero p{color:rgba(255,255,255,.65);font-size:12.5px;margin-bottom:20px;}
.swrap{max-width:600px;margin:0 auto;position:relative;}
.sico{position:absolute;left:14px;top:50%;transform:translateY(-50%);font-size:15px;pointer-events:none;color:var(--t3);}
#msearch{width:100%;padding:13px 44px 13px 42px;border:none;border-radius:10px;font-size:14px;font-family:'DM Sans',sans-serif;background:#fff;color:var(--t1);outline:none;box-shadow:0 6px 24px rgba(0,0,0,.2);}
#msearch:focus{box-shadow:0 6px 28px rgba(0,0,0,.25),0 0 0 3px rgba(255,255,255,.25);}
.sclear{position:absolute;right:12px;top:50%;transform:translateY(-50%);background:none;border:none;cursor:pointer;color:var(--t3);font-size:13px;display:none;}
.hstats{display:flex;justify-content:center;gap:24px;margin-top:16px;}
.hstat{color:rgba(255,255,255,.65);font-size:11.5px;}
.hstat strong{color:#fff;font-size:15px;font-weight:600;display:block;line-height:1.2;}

/* ── QUICK TILES ── */
.tiles-wrap{max-width:1100px;margin:0 auto;padding:20px 24px 4px;}
.tiles-label{font-size:10px;font-weight:600;text-transform:uppercase;letter-spacing:.8px;color:var(--t3);margin-bottom:10px;}
.tiles{display:grid;grid-template-columns:repeat(auto-fill,minmax(130px,1fr));gap:9px;margin-bottom:18px;}
.tile{background:var(--surface);border:0.5px solid var(--border);border-radius:10px;padding:12px 14px;cursor:pointer;transition:all .15s;display:flex;flex-direction:column;gap:5px;}
.tile:hover{border-color:rgba(45,106,79,.35);box-shadow:0 2px 8px rgba(0,0,0,.06);transform:translateY(-1px);}
.tile-ico{font-size:20px;line-height:1;}
.tile-name{font-size:12px;font-weight:600;color:var(--t1);}
.tile-sub{font-size:10.5px;color:var(--t3);}

/* ── DASHBOARD ── */
.dash-grid{display:grid;grid-template-columns:1fr 1fr 1fr;gap:12px;max-width:1100px;margin:0 auto;padding:0 24px 24px;}
.dash-card{background:var(--surface);border:0.5px solid var(--border);border-radius:11px;padding:16px;}
.dash-card.wide{grid-column:span 2;}
.dash-card h3{font-size:12px;font-weight:600;text-transform:uppercase;letter-spacing:.7px;color:var(--t3);margin-bottom:12px;}
.dash-announce{display:flex;flex-direction:column;gap:8px;}
.ann-item{padding:8px 10px;border-radius:7px;font-size:12px;line-height:1.5;border-left:3px solid transparent;}
.ann-green{background:var(--green-bg);border-color:var(--jade);color:var(--green-t);}
.ann-amber{background:var(--amber-bg);border-color:#D4860A;color:var(--amber-t);}
.ann-blue{background:var(--blue-bg);border-color:#378ADD;color:var(--blue-t);}
.ann-red{background:var(--red-bg);border-color:#E24B4A;color:var(--red-t);}
.dash-contacts{display:flex;flex-direction:column;gap:7px;}
.dc-item{display:flex;align-items:center;justify-content:space-between;font-size:12px;}
.dc-name{font-weight:500;color:var(--t1);}
.dc-phone{color:var(--jade);font-size:11.5px;text-decoration:none;}
.dash-links{display:grid;grid-template-columns:1fr 1fr;gap:6px;}
.ql-btn{padding:8px 10px;background:var(--bg);border:0.5px solid var(--border);border-radius:7px;font-size:11.5px;font-family:'DM Sans',sans-serif;cursor:pointer;color:var(--t2);text-align:left;display:flex;align-items:center;gap:6px;transition:all .12s;}
.ql-btn:hover{background:var(--jade-xlight);color:var(--jade-dark);border-color:rgba(45,106,79,.3);}
.opd-status{display:flex;gap:10px;margin-bottom:8px;}
.opd-pill{padding:5px 12px;border-radius:20px;font-size:11.5px;font-weight:500;}

/* ── FILTER TABS ── */
.ftabs{background:var(--surface);border-bottom:1px solid var(--border);padding:0 24px;display:flex;gap:2px;overflow-x:auto;scrollbar-width:none;}
.ftabs::-webkit-scrollbar{display:none;}
.ftab{padding:11px 14px;font-size:12.5px;font-weight:500;border:none;background:none;cursor:pointer;color:var(--t2);border-bottom:2px solid transparent;white-space:nowrap;transition:all .15s;}
.ftab:hover{color:var(--jade);}
.ftab.active{color:var(--jade);border-bottom-color:var(--jade);}
.fcnt{background:var(--jade-light);color:var(--jade-dark);border-radius:20px;padding:1px 6px;font-size:10px;margin-left:4px;font-weight:600;}

/* ── 2-COL LAYOUT ── */
.twocol{display:grid;grid-template-columns:200px 1fr;gap:18px;padding:20px 24px;}
.sidebar{display:flex;flex-direction:column;gap:12px;}
.sc{background:var(--surface);border:0.5px solid var(--border);border-radius:11px;padding:13px 14px;}
.sc-ttl{font-size:10px;font-weight:600;text-transform:uppercase;letter-spacing:.8px;color:var(--t3);margin-bottom:9px;}
.si{display:flex;align-items:center;gap:7px;padding:5px 7px;border-radius:6px;cursor:pointer;font-size:12px;color:var(--t2);transition:background .1s;}
.si:hover,.si.active{background:var(--jade-light);color:var(--jade-dark);}
.sdot{width:7px;height:7px;border-radius:50%;flex-shrink:0;}
.qa{width:100%;padding:6px 10px;border-radius:7px;border:1px solid var(--border);background:none;font-size:11.5px;font-family:'DM Sans',sans-serif;cursor:pointer;color:var(--t2);text-align:left;margin-bottom:4px;transition:all .1s;display:flex;align-items:center;gap:6px;}
.qa:hover{background:var(--bg);border-color:var(--jade-mid);color:var(--jade-dark);}
.cinfo{font-size:11.5px;color:var(--t2);line-height:1.75;}
.cinfo a{color:var(--jade);text-decoration:none;}

/* ── CARDS ── */
.results{display:flex;flex-direction:column;gap:9px;}
.rh{display:flex;align-items:center;justify-content:space-between;margin-bottom:6px;}
.rcnt{font-size:12px;color:var(--t3);}
.ssort{font-size:12px;padding:5px 9px;border:1px solid var(--border);border-radius:6px;background:var(--surface);font-family:'DM Sans',sans-serif;color:var(--t2);cursor:pointer;}

.card{background:var(--surface);border:0.5px solid var(--border);border-radius:11px;padding:15px 17px;transition:border-color .15s,box-shadow .15s;display:flex;gap:13px;}
.card:hover{border-color:rgba(45,106,79,.28);box-shadow:0 2px 10px rgba(0,0,0,.05);}
.av{width:40px;height:40px;border-radius:9px;display:flex;align-items:center;justify-content:center;font-size:12px;font-weight:600;flex-shrink:0;}
.cb{flex:1;min-width:0;}
.ctop{display:flex;align-items:center;gap:6px;flex-wrap:wrap;margin-bottom:2px;}
.cname{font-size:13.5px;font-weight:600;}
.badge{font-size:10px;padding:2px 7px;border-radius:20px;font-weight:500;}
.b-doc{background:var(--blue-bg);color:var(--blue-t);}
.b-spec{background:var(--purple-bg);color:var(--purple-t);}
.b-svc{background:var(--green-bg);color:var(--green-t);}
.b-lab{background:var(--amber-bg);color:var(--amber-t);}
.b-info{background:var(--gray-bg);color:var(--gray-t);}
.b-staff{background:var(--pink-bg);color:var(--pink-t);}
.b-vendor{background:var(--coral-bg);color:var(--coral-t);}
.b-sop{background:var(--green-bg);color:var(--green-t);}
.b-doc-file{background:var(--blue-bg);color:var(--blue-t);}
.avail{display:inline-flex;align-items:center;gap:4px;font-size:10px;padding:2px 7px;border-radius:20px;}
.av-y{background:var(--green-bg);color:var(--green-t);}
.av-p{background:var(--amber-bg);color:var(--amber-t);}
.avail-dot{width:5px;height:5px;border-radius:50%;}
.av-y .avail-dot{background:#2D9E4A;}
.av-p .avail-dot{background:#D4860A;}
.csub{font-size:11.5px;color:var(--t3);margin-bottom:4px;}
.cdesc{font-size:12.5px;color:var(--t2);line-height:1.55;margin-bottom:7px;}
.cmeta{display:flex;gap:12px;flex-wrap:wrap;margin-bottom:5px;}
.mi{font-size:11px;color:var(--t2);display:flex;align-items:center;gap:4px;}
.cactions{display:flex;gap:4px;flex-wrap:wrap;}
.bsm{padding:4px 10px;border-radius:6px;font-size:11px;font-family:'DM Sans',sans-serif;cursor:pointer;font-weight:500;border:1px solid var(--border);background:none;color:var(--t2);transition:all .1s;}
.bsm:hover{background:var(--bg);}
.bsm.p{background:var(--jade);color:#fff;border-color:var(--jade);}
.bsm.p:hover{background:var(--jade-dark);}
.bsm.warn{background:none;border-color:#E24B4A;color:#E24B4A;}
.bsm.warn:hover{background:var(--red-bg);}
.det{display:none;border-top:1px solid var(--border);margin-top:9px;padding-top:9px;}
.det.open{display:block;}
.det-grid{display:grid;grid-template-columns:1fr 1fr;gap:10px;}
.det-h{font-size:10px;font-weight:600;color:var(--t3);text-transform:uppercase;letter-spacing:.6px;margin-bottom:4px;}
.det-row{font-size:11px;color:var(--t2);padding:2px 0;display:flex;gap:5px;}
.det-lbl{color:var(--t3);min-width:70px;flex-shrink:0;}
.tag-list{display:flex;gap:4px;flex-wrap:wrap;margin-top:2px;}
.tag{background:var(--bg);color:var(--t2);font-size:10px;padding:2px 7px;border-radius:4px;border:1px solid var(--border);}
.empty{text-align:center;padding:48px 20px;color:var(--t3);}
.empty .ei{font-size:32px;margin-bottom:10px;}
.empty h3{font-size:14px;font-weight:500;color:var(--t2);margin-bottom:4px;}

/* ── CREDENTIALS PANEL (inside card) ── */
.cred-panel{background:var(--jade-xlight);border:1px solid rgba(45,106,79,.15);border-radius:8px;padding:10px 13px;margin-top:8px;}
.cred-panel .det-h{color:var(--jade-dark);}
.cred-row{display:flex;gap:8px;align-items:center;padding:3px 0;font-size:11.5px;}
.cred-lbl{color:var(--jade-dark);font-weight:500;min-width:100px;}
.cred-val{color:var(--t2);flex:1;word-break:break-all;}
.cred-copy{background:none;border:1px solid rgba(45,106,79,.3);border-radius:5px;padding:2px 7px;font-size:10px;cursor:pointer;color:var(--jade-dark);font-family:'DM Sans',sans-serif;}
.cred-copy:hover{background:var(--jade-light);}

/* ── SECTION HEADER ── */
.sec-hdr{display:flex;align-items:center;justify-content:space-between;margin-bottom:16px;}
.sec-hdr h2{font-size:17px;font-weight:600;color:var(--t1);}
.sec-hdr p{font-size:12px;color:var(--t3);margin-top:2px;}

/* ── STAFF GRID ── */
.staff-grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(260px,1fr));gap:12px;}
.staff-card{background:var(--surface);border:0.5px solid var(--border);border-radius:11px;padding:16px;}
.staff-top{display:flex;align-items:center;gap:11px;margin-bottom:10px;}
.staff-av{width:44px;height:44px;border-radius:50%;display:flex;align-items:center;justify-content:center;font-size:14px;font-weight:600;flex-shrink:0;}
.staff-name{font-size:14px;font-weight:600;}
.staff-role{font-size:11.5px;color:var(--t3);}
.staff-dept{font-size:10.5px;margin-top:2px;}
.staff-detail{font-size:11.5px;color:var(--t2);line-height:1.65;}
.staff-row{display:flex;align-items:center;gap:6px;margin-bottom:3px;}
.staff-actions{display:flex;gap:5px;margin-top:10px;}

/* ── SOP CARDS ── */
.sop-grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(280px,1fr));gap:12px;}
.sop-card{background:var(--surface);border:0.5px solid var(--border);border-radius:11px;padding:16px;cursor:pointer;transition:all .15s;}
.sop-card:hover{border-color:rgba(45,106,79,.3);box-shadow:0 2px 10px rgba(0,0,0,.06);}
.sop-top{display:flex;align-items:flex-start;justify-content:space-between;margin-bottom:8px;}
.sop-title{font-size:14px;font-weight:600;color:var(--t1);}
.sop-dept-tag{font-size:10px;padding:2px 8px;border-radius:20px;background:var(--jade-light);color:var(--jade-dark);font-weight:500;}
.sop-desc{font-size:12px;color:var(--t2);line-height:1.55;margin-bottom:10px;}
.sop-meta{display:flex;gap:10px;flex-wrap:wrap;font-size:10.5px;color:var(--t3);margin-bottom:10px;}
.sop-steps{border-top:1px solid var(--border);padding-top:8px;margin-top:4px;}
.sop-step{font-size:11.5px;color:var(--t2);padding:3px 0;display:flex;gap:7px;}
.sop-step-num{background:var(--jade);color:#fff;border-radius:50%;width:16px;height:16px;display:flex;align-items:center;justify-content:center;font-size:9px;font-weight:600;flex-shrink:0;margin-top:1px;}
.sop-actions{display:flex;gap:5px;margin-top:10px;}
.ver-badge{display:inline-flex;align-items:center;gap:3px;background:var(--gray-bg);color:var(--gray-t);border-radius:4px;padding:1px 7px;font-size:10px;font-weight:600;}

/* ── VENDOR CARDS ── */
.vendor-grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(280px,1fr));gap:12px;}
.vendor-card{background:var(--surface);border:0.5px solid var(--border);border-radius:11px;padding:16px;transition:all .15s;}
.vendor-card:hover{border-color:rgba(45,106,79,.28);box-shadow:0 2px 10px rgba(0,0,0,.05);}
.vendor-name{font-size:14px;font-weight:600;margin-bottom:3px;}
.vendor-cat{font-size:10px;padding:2px 8px;border-radius:20px;font-weight:500;margin-bottom:8px;display:inline-block;}
.vendor-detail{font-size:11.5px;color:var(--t2);line-height:1.65;margin-bottom:10px;}
.vendor-row{display:flex;align-items:center;gap:6px;margin-bottom:3px;}
.vendor-actions{display:flex;gap:5px;flex-wrap:wrap;margin-top:10px;}

/* ── DOCUMENT HUB ── */
.doc-grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(240px,1fr));gap:10px;}
.doc-card{background:var(--surface);border:0.5px solid var(--border);border-radius:10px;padding:14px;transition:all .15s;}
.doc-card:hover{border-color:rgba(45,106,79,.28);box-shadow:0 2px 8px rgba(0,0,0,.05);}
.doc-ico{font-size:24px;margin-bottom:8px;}
.doc-title{font-size:13px;font-weight:600;margin-bottom:3px;}
.doc-cat{font-size:10px;padding:1px 7px;border-radius:20px;background:var(--blue-bg);color:var(--blue-t);font-weight:500;margin-bottom:6px;display:inline-block;}
.doc-meta{font-size:10.5px;color:var(--t3);margin-bottom:8px;line-height:1.5;}
.doc-actions{display:flex;gap:4px;flex-wrap:wrap;}

/* ── CREDENTIAL VAULT ── */
.vault-locked{text-align:center;padding:60px 20px;}
.vault-locked .vault-ico{font-size:48px;margin-bottom:16px;}
.vault-locked h3{font-size:18px;font-weight:600;margin-bottom:6px;}
.vault-locked p{font-size:13px;color:var(--t3);margin-bottom:20px;}
.pin-input-wrap{display:flex;gap:8px;justify-content:center;margin-bottom:12px;}
.pin-digit{width:44px;height:52px;border:2px solid var(--border);border-radius:9px;font-size:20px;text-align:center;font-family:'DM Sans',sans-serif;color:var(--t1);outline:none;transition:border-color .15s;}
.pin-digit:focus{border-color:var(--jade);}
.vault-unlocked{display:none;}
.vault-unlocked.open{display:block;}
.cred-vault-grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(280px,1fr));gap:12px;padding:20px 24px;}
.cred-vault-card{background:var(--surface);border:0.5px solid var(--border);border-radius:11px;padding:16px;}
.cred-system-name{font-size:14px;font-weight:600;margin-bottom:4px;}
.cred-system-type{font-size:10px;padding:2px 8px;border-radius:20px;background:var(--jade-xlight);color:var(--jade-dark);font-weight:500;margin-bottom:10px;display:inline-block;}
.cred-field{margin-bottom:8px;}
.cred-field-label{font-size:10px;font-weight:600;text-transform:uppercase;letter-spacing:.5px;color:var(--t3);margin-bottom:3px;}
.cred-field-value{display:flex;align-items:center;gap:7px;background:var(--bg);border:0.5px solid var(--border);border-radius:6px;padding:6px 10px;}
.cred-field-text{font-size:12px;font-family:monospace;color:var(--t1);flex:1;word-break:break-all;}
.cred-eye{background:none;border:none;cursor:pointer;font-size:13px;color:var(--t3);}
.cred-copy-btn{background:none;border:1px solid var(--border);border-radius:5px;padding:2px 7px;font-size:10px;cursor:pointer;color:var(--t2);font-family:'DM Sans',sans-serif;}
.cred-copy-btn:hover{background:var(--jade-xlight);color:var(--jade-dark);}
.cred-updated{font-size:10.5px;color:var(--t3);margin-top:6px;}

/* ── ADMIN PANEL ── */
.admin-section{max-width:1100px;margin:0 auto;padding:20px 24px;}
.admin-group{background:var(--surface);border:0.5px solid var(--border);border-radius:11px;padding:20px;margin-bottom:16px;}
.admin-group h3{font-size:14px;font-weight:600;margin-bottom:12px;color:var(--jade-dark);}
.admin-row{display:flex;gap:10px;align-items:center;flex-wrap:wrap;margin-bottom:8px;}
.admin-stat{background:var(--bg);border-radius:8px;padding:10px 16px;display:flex;flex-direction:column;gap:2px;flex:1;min-width:100px;}
.admin-stat-val{font-size:22px;font-weight:700;color:var(--jade-dark);}
.admin-stat-label{font-size:11px;color:var(--t3);}
.admin-schema{background:var(--bg);border-radius:8px;padding:12px;font-size:11.5px;color:var(--t2);font-family:monospace;line-height:1.6;overflow-x:auto;}

/* ── GLOBAL SEARCH RESULTS ── */
.search-results-page{max-width:800px;margin:0 auto;padding:20px 24px;}
.sr-group{margin-bottom:20px;}
.sr-group-title{font-size:10.5px;font-weight:700;text-transform:uppercase;letter-spacing:.8px;color:var(--t3);padding-bottom:6px;border-bottom:1px solid var(--border);margin-bottom:8px;}
.sr-item{display:flex;align-items:center;gap:10px;padding:8px 10px;background:var(--surface);border:0.5px solid var(--border);border-radius:8px;margin-bottom:6px;cursor:pointer;transition:all .12s;}
.sr-item:hover{border-color:rgba(45,106,79,.3);background:var(--jade-xlight);}
.sr-item-ico{font-size:18px;flex-shrink:0;}
.sr-item-body{flex:1;min-width:0;}
.sr-item-name{font-size:13px;font-weight:600;}
.sr-item-sub{font-size:11px;color:var(--t3);}
.sr-item-type{font-size:10px;padding:1px 6px;border-radius:20px;background:var(--jade-light);color:var(--jade-dark);font-weight:500;white-space:nowrap;}

/* ── MODAL ── */
.overlay{display:none;position:fixed;inset:0;background:rgba(0,0,0,.38);z-index:200;align-items:center;justify-content:center;}
.overlay.open{display:flex;}
.modal{background:var(--surface);border-radius:14px;padding:22px 24px;width:520px;max-width:96vw;max-height:90vh;overflow-y:auto;}
.modal h2{font-size:16px;font-weight:600;margin-bottom:16px;color:var(--jade-dark);}
.fg{margin-bottom:11px;}
.fl{font-size:11px;font-weight:600;color:var(--t2);margin-bottom:4px;display:block;text-transform:uppercase;letter-spacing:.4px;}
.fi{width:100%;padding:8px 11px;border:1px solid var(--border);border-radius:7px;font-size:13px;font-family:'DM Sans',sans-serif;color:var(--t1);background:var(--surface);outline:none;}
.fi:focus{border-color:var(--jade);box-shadow:0 0 0 3px rgba(45,106,79,.1);}
.fr{display:grid;grid-template-columns:1fr 1fr;gap:10px;}
.mact{display:flex;justify-content:flex-end;gap:7px;margin-top:16px;}
.btn{padding:8px 16px;border-radius:7px;font-size:12.5px;font-weight:500;font-family:'DM Sans',sans-serif;cursor:pointer;border:1px solid var(--border);background:none;color:var(--t2);transition:all .1s;}
.btn.p{background:var(--jade);color:#fff;border-color:var(--jade);}
.btn.p:hover{background:var(--jade-dark);}
.btn.d{background:var(--red-bg);color:var(--red-t);border-color:var(--red-t);}
.cred-section{background:var(--jade-xlight);border:1px solid rgba(45,106,79,.15);border-radius:8px;padding:12px;margin-top:4px;}
.cred-section .fl{color:var(--jade-dark);}
.sep{border:none;border-top:1px solid var(--border);margin:14px 0;}
.modal-tabs{display:flex;gap:0;border-bottom:1px solid var(--border);margin-bottom:16px;}
.mtab{padding:8px 14px;font-size:12px;font-weight:500;border:none;background:none;cursor:pointer;color:var(--t2);border-bottom:2px solid transparent;}
.mtab.active{color:var(--jade);border-bottom-color:var(--jade);}
.mtab-pane{display:none;}
.mtab-pane.active{display:block;}
.sop-steps-editor{display:flex;flex-direction:column;gap:6px;}
.sop-step-row{display:flex;gap:6px;align-items:center;}
.sop-step-row .fi{flex:1;}
.sop-step-row .btn{padding:5px 10px;font-size:11px;}

/* ── FAB ── */
.fab{position:fixed;bottom:22px;right:22px;background:var(--jade);color:#fff;border:none;border-radius:50px;padding:10px 17px;font-size:12px;font-weight:600;font-family:'DM Sans',sans-serif;cursor:pointer;display:flex;align-items:center;gap:6px;box-shadow:0 4px 16px rgba(27,67,50,.45);transition:transform .15s,box-shadow .15s;z-index:30;}
.fab:hover{transform:translateY(-2px);box-shadow:0 6px 20px rgba(27,67,50,.55);}
.fab-menu{position:fixed;bottom:65px;right:22px;background:var(--surface);border:0.5px solid var(--border);border-radius:10px;padding:6px;box-shadow:0 6px 24px rgba(0,0,0,.14);z-index:31;display:none;flex-direction:column;gap:2px;min-width:160px;}
.fab-menu.open{display:flex;}
.fab-item{padding:8px 12px;border-radius:7px;font-size:12.5px;cursor:pointer;color:var(--t2);display:flex;align-items:center;gap:8px;transition:background .1s;border:none;background:none;font-family:'DM Sans',sans-serif;text-align:left;}
.fab-item:hover{background:var(--jade-xlight);color:var(--jade-dark);}

mark{background:#b7e4c7;border-radius:2px;padding:0 1px;}
@media(max-width:720px){
  .twocol{grid-template-columns:1fr;padding:14px;}
  .sidebar{display:none;}
  .staff-grid{grid-template-columns:1fr;}
  .det-grid{grid-template-columns:1fr;}
  .dash-grid{grid-template-columns:1fr;}
  .dash-card.wide{grid-column:span 1;}
  .tiles{grid-template-columns:repeat(4,1fr);}
}
</style>
</head>
<body>

<!-- TOPBAR -->
<div class="topbar">
  <div class="brand">&#127807; Jade Clinics <span class="brand-pill">Internal OS</span></div>
  <div class="tright">
    <a href="tel:9505900500" class="tlink">&#128222; 9505900500</a>
    <a href="https://jadeclinics.in" target="_blank" class="tlink">Website &#8599;</a>
    <button class="admin-toggle" id="admin-toggle-btn" onclick="toggleAdminMode()">&#128274; Admin Mode</button>
    <span id="clock"></span>
  </div>
</div>

<!-- NAV -->
<div class="nav">
  <button class="ntab active" data-page="dashboard">&#128200; Dashboard</button>
  <button class="ntab" data-page="search">&#128269; Search</button>
  <button class="ntab" data-page="sops">&#128196; SOPs <span class="nbadge" id="nb-sops">0</span></button>
  <button class="ntab" data-page="directory">&#129657; Doctors <span class="nbadge" id="nb-dir">0</span></button>
  <button class="ntab" data-page="staff">&#128101; Staff <span class="nbadge" id="nb-staff">0</span></button>
  <button class="ntab" data-page="vendors">&#128230; Vendors <span class="nbadge" id="nb-vendors">0</span></button>
  <button class="ntab" data-page="documents">&#128193; Documents <span class="nbadge" id="nb-docs">0</span></button>
  <button class="ntab" data-page="credentials">&#128274; Credentials</button>
  <button class="ntab" data-page="admin">&#9881;&#65039; Admin</button>
</div>

<!-- ══════════════════ PAGE: DASHBOARD ══════════════════ -->
<div id="page-dashboard" class="page active">
  <div class="hero">
    <h1>Jade Clinics Internal Operations Portal</h1>
    <p>Search doctors, SOPs, vendors, documents, staff &amp; credentials</p>
    <div class="swrap">
      <span class="sico">&#128269;</span>
      <input type="text" id="msearch" placeholder="Search clinic operations, doctors, vendors, SOPs, credentials..." autocomplete="off">
      <button class="sclear" id="sclear">&#10005;</button>
    </div>
    <div class="hstats">
      <div class="hstat"><strong id="st-doc">0</strong>Doctors</div>
      <div class="hstat"><strong id="st-staff">0</strong>Staff</div>
      <div class="hstat"><strong id="st-sop">0</strong>SOPs</div>
      <div class="hstat"><strong id="st-vendor">0</strong>Vendors</div>
    </div>
  </div>
  <div class="tiles-wrap">
    <div class="tiles-label">Quick Access</div>
    <div class="tiles">
      <div class="tile" onclick="goTab('sops');setTimeout(()=>filterSop('Front Desk'),100)"><div class="tile-ico">&#128203;</div><div class="tile-name">Patient Flow</div><div class="tile-sub">Front Desk SOP</div></div>
      <div class="tile" onclick="goTab('sops');setTimeout(()=>filterSop('Billing'),100)"><div class="tile-ico">&#128184;</div><div class="tile-name">Billing SOP</div><div class="tile-sub">Cash &amp; Refunds</div></div>
      <div class="tile" onclick="goTab('directory')"><div class="tile-ico">&#129657;</div><div class="tile-name">Doctors</div><div class="tile-sub">All Consultants</div></div>
      <div class="tile" onclick="goTab('vendors')"><div class="tile-ico">&#128230;</div><div class="tile-name">Vendors</div><div class="tile-sub">Contacts &amp; SLA</div></div>
      <div class="tile" onclick="goTab('sops');setTimeout(()=>filterSop('Lab'),100)"><div class="tile-ico">&#128300;</div><div class="tile-name">Lab SOP</div><div class="tile-sub">Lab Processes</div></div>
      <div class="tile" onclick="goTab('sops');setTimeout(()=>filterSop('Radiology'),100)"><div class="tile-ico">&#128247;</div><div class="tile-name">Radiology</div><div class="tile-sub">Scan &amp; Report SOP</div></div>
      <div class="tile" onclick="searchGlobal('emergency')"><div class="tile-ico">&#128680;</div><div class="tile-name">Emergency</div><div class="tile-sub">Emergency Numbers</div></div>
      <div class="tile" onclick="goTab('documents')"><div class="tile-ico">&#128193;</div><div class="tile-name">Documents</div><div class="tile-sub">Files &amp; Policies</div></div>
    </div>
  </div>

  <div class="dash-grid">
    <div class="dash-card">
      <h3>&#128308; Daily Announcements</h3>
      <div class="dash-announce">
        <div class="ann-item ann-green">&#9989; OPD is open — Mon–Sat 10AM–9PM, Sunday 11AM–1PM</div>
        <div class="ann-item ann-amber" id="ann-edit1" contenteditable="false">&#128203; Update weekly doctor schedule on Monday morning</div>
        <div class="ann-item ann-blue" contenteditable="false" id="ann-edit2">&#128300; Lab sample collection starts from 7AM daily</div>
      </div>
    </div>
    <div class="dash-card">
      <h3>&#128222; Emergency Contacts</h3>
      <div class="dash-contacts">
        <div class="dc-item"><span class="dc-name">&#127807; Jade Clinics Main</span><a class="dc-phone" href="tel:9505900500">9505900500</a></div>
        <div class="dc-item"><span class="dc-name">&#127807; Alternate Line</span><a class="dc-phone" href="tel:9281430500">9281430500</a></div>
        <div class="dc-item"><span class="dc-name">&#128680; Ambulance</span><a class="dc-phone" href="tel:108">108</a></div>
        <div class="dc-item"><span class="dc-name">&#127973; Fire / Emergency</span><a class="dc-phone" href="tel:101">101</a></div>
        <div class="dc-item"><span class="dc-name">&#128138; Pharmacy</span><a class="dc-phone" href="tel:9505900500">9505900500</a></div>
        <div class="dc-item"><span class="dc-name">&#128300; Lab Desk</span><a class="dc-phone" href="tel:9505900500">9505900500</a></div>
      </div>
    </div>
    <div class="dash-card">
      <h3>&#9881;&#65039; OPD Status</h3>
      <div class="opd-status">
        <span class="opd-pill av-y">&#128994; Open</span>
        <span class="opd-pill" style="background:var(--blue-bg);color:var(--blue-t)">&#128100; 22+ Specialities</span>
      </div>
      <div class="cinfo" style="font-size:12px;">
        <div style="margin-bottom:5px">&#128205; 3rd Floor, KFC Building, MN CRUX, Kokapet, Hyd 500075</div>
        <div style="margin-bottom:5px">&#128337; Mon–Sat 10AM–9PM &nbsp;|&nbsp; Sunday 11AM–1PM</div>
        <div>&#128138; In-house Pharmacy &nbsp;|&nbsp; &#128300; Full Lab Diagnostics</div>
      </div>
    </div>
    <div class="dash-card wide">
      <h3>&#9889; Quick Operation Links</h3>
      <div class="dash-links">
        <button class="ql-btn" onclick="goTab('sops');setTimeout(()=>filterSop('Front Desk'),100)">&#128203; Registration Workflow</button>
        <button class="ql-btn" onclick="goTab('sops');setTimeout(()=>filterSop('Billing'),100)">&#128184; Insurance &amp; Billing SOP</button>
        <button class="ql-btn" onclick="goTab('sops');setTimeout(()=>filterSop('Billing'),100)">&#128260; Refund Process</button>
        <button class="ql-btn" onclick="searchGlobal('escalation')">&#128680; Escalation Matrix</button>
        <button class="ql-btn" onclick="searchGlobal('emergency protocol')">&#128681; Emergency Protocol</button>
        <button class="ql-btn" onclick="goTab('vendors')">&#128230; Vendor Support</button>
        <button class="ql-btn" onclick="goTab('documents')">&#128193; Policy Documents</button>
        <button class="ql-btn" onclick="goTab('credentials')">&#128274; System Credentials</button>
      </div>
    </div>
  </div>
</div>

<!-- ══════════════════ PAGE: GLOBAL SEARCH ══════════════════ -->
<div id="page-search" class="page">
  <div class="hero" style="padding:24px 24px 30px;">
    <div class="swrap">
      <span class="sico">&#128269;</span>
      <input type="text" id="gsearch" placeholder="Search clinic operations, doctors, vendors, SOPs, credentials..." autocomplete="off">
      <button class="sclear" id="gsclear">&#10005;</button>
    </div>
  </div>
  <div id="global-search-results" class="search-results-page">
    <div style="text-align:center;padding:40px 20px;color:var(--t3);font-size:13px;">Type to search across all sections — doctors, SOPs, vendors, staff, documents and credentials.</div>
  </div>
</div>

<!-- ══════════════════ PAGE: SOPs ══════════════════ -->
<div id="page-sops" class="page">
  <div style="padding:20px 24px;">
    <div class="sec-hdr">
      <div>
        <h2>&#128196; SOP Knowledge Base</h2>
        <p>Standard Operating Procedures — searchable, editable, versioned</p>
      </div>
      <div style="display:flex;gap:8px;align-items:center;">
        <select id="sop-dept-filter" class="ssort" style="font-size:12px;"><option value="all">All Departments</option><option>Front Desk</option><option>Billing</option><option>Lab</option><option>Radiology</option><option>Pharmacy</option><option>Nursing</option><option>Admin</option></select>
        <button class="bsm p" onclick="openSopModal()">&#43; Add SOP</button>
      </div>
    </div>
    <input type="text" id="sop-search" class="fi" style="margin-bottom:16px;max-width:400px;" placeholder="Search SOPs by title, department, keyword...">
    <div class="sop-grid" id="sop-grid"></div>
  </div>
</div>

<!-- ══════════════════ PAGE: DIRECTORY (Doctors) ══════════════════ -->
<div id="page-directory" class="page">
  <div class="ftabs" id="ftabs">
    <button class="ftab active" data-cat="all">All <span class="fcnt" id="fcnt-all">0</span></button>
    <button class="ftab" data-cat="doctor">Doctors <span class="fcnt" id="fcnt-doctor">0</span></button>
    <button class="ftab" data-cat="specialist">Specialists <span class="fcnt" id="fcnt-specialist">0</span></button>
    <button class="ftab" data-cat="service">Services <span class="fcnt" id="fcnt-service">0</span></button>
    <button class="ftab" data-cat="lab">Lab &amp; Diagnostics <span class="fcnt" id="fcnt-lab">0</span></button>
    <button class="ftab" data-cat="info">Clinic Info <span class="fcnt" id="fcnt-info">0</span></button>
  </div>
  <div class="twocol">
    <div class="sidebar">
      <div class="sc">
        <div class="sc-ttl">Specialities</div>
        <div class="si active" data-dept="all"><span class="sdot" style="background:#2D9E4A"></span>All</div>
        <div class="si" data-dept="General Medicine"><span class="sdot" style="background:#378ADD"></span>General Medicine</div>
        <div class="si" data-dept="Nephrology"><span class="sdot" style="background:#D85A30"></span>Nephrology</div>
        <div class="si" data-dept="Radiology"><span class="sdot" style="background:#7F77DD"></span>Radiology</div>
        <div class="si" data-dept="Orthopaedics"><span class="sdot" style="background:#1D9E75"></span>Orthopaedics</div>
        <div class="si" data-dept="ENT"><span class="sdot" style="background:#EF9F27"></span>ENT</div>
        <div class="si" data-dept="Dermatology"><span class="sdot" style="background:#D4537E"></span>Dermatology</div>
        <div class="si" data-dept="OBG"><span class="sdot" style="background:#639922"></span>OBG</div>
        <div class="si" data-dept="Paediatrics"><span class="sdot" style="background:#E24B4A"></span>Paediatrics</div>
        <div class="si" data-dept="Cardiology"><span class="sdot" style="background:#D85A30"></span>Cardiology</div>
        <div class="si" data-dept="Pulmonology"><span class="sdot" style="background:#378ADD"></span>Pulmonology</div>
        <div class="si" data-dept="Neurology"><span class="sdot" style="background:#0F6E56"></span>Neurology</div>
        <div class="si" data-dept="Urology"><span class="sdot" style="background:#7F77DD"></span>Urology</div>
        <div class="si" data-dept="Oncology"><span class="sdot" style="background:#888780"></span>Oncology</div>
        <div class="si" data-dept="Physiotherapy"><span class="sdot" style="background:#1D9E75"></span>Physiotherapy</div>
      </div>
      <div class="sc">
        <div class="sc-ttl">Quick Links</div>
        <button class="qa" onclick="setDirQ('on-call')">&#128222; On-Call / Emergency</button>
        <button class="qa" onclick="setDirQ('visiting')">&#128203; Visiting Doctors</button>
        <button class="qa" onclick="setDirQ('diagnostic')">&#128300; Diagnostics</button>
        <button class="qa" onclick="setDirQ('pharmacy')">&#128138; Pharmacy</button>
        <button class="qa" onclick="openDirModal()">&#43; Add Entry</button>
      </div>
      <div class="sc">
        <div class="sc-ttl">Clinic Info</div>
        <div class="cinfo">
          <div style="margin-bottom:5px">&#128205; 3rd Floor, KFC Building, MN CRUX, Kokapet, Hyd 500075</div>
          <div style="margin-bottom:5px">&#128222; <a href="tel:9505900500">9505900500</a> / <a href="tel:9281430500">9281430500</a></div>
          <div style="margin-bottom:5px">&#128337; Mon–Sat: 10AM–9PM<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Sunday: 11AM–1PM</div>
          <div>&#128138; In-house pharmacy</div>
        </div>
      </div>
    </div>
    <div>
      <div class="rh">
        <span class="rcnt" id="rcnt"></span>
        <select class="ssort" id="ssort"><option value="name">Sort: Name</option><option value="dept">Sort: Dept</option><option value="cat">Sort: Category</option></select>
      </div>
      <div class="results" id="rcon"></div>
    </div>
  </div>
</div>

<!-- ══════════════════ PAGE: STAFF ══════════════════ -->
<div id="page-staff" class="page">
  <div style="padding:20px 24px;">
    <div class="sec-hdr">
      <div>
        <h2>&#128101; Staff Directory</h2>
        <p>All clinic staff — roles, contact info, department &amp; credentials</p>
      </div>
      <div style="display:flex;gap:8px;align-items:center;">
        <select id="staff-dept-filter" class="ssort" style="font-size:12px;">
          <option value="all">All Departments</option>
          <option>Reception</option><option>Nursing</option><option>Lab</option><option>Pharmacy</option>
          <option>Radiology</option><option>Admin</option><option>Housekeeping</option><option>IT</option>
        </select>
        <button class="bsm p" onclick="openStaffModal()">&#43; Add Staff</button>
      </div>
    </div>
    <input type="text" id="staff-search" class="fi" style="margin-bottom:16px;max-width:400px;" placeholder="Search staff by name, role, dept...">
    <div class="staff-grid" id="staff-grid"></div>
  </div>
</div>

<!-- ══════════════════ PAGE: VENDORS ══════════════════ -->
<div id="page-vendors" class="page">
  <div style="padding:20px 24px;">
    <div class="sec-hdr">
      <div>
        <h2>&#128230; Vendor Directory</h2>
        <p>Medical &amp; support vendors — contacts, SLA and support hours</p>
      </div>
      <div style="display:flex;gap:8px;align-items:center;">
        <select id="vendor-cat-filter" class="ssort" style="font-size:12px;">
          <option value="all">All Categories</option>
          <option>Medical Vendor</option><option>Diagnostics Partner</option><option>Pharmacy Supplier</option>
          <option>IT Support</option><option>Internet/Telecom</option><option>Biomedical</option><option>Housekeeping</option><option>Printer/Office</option><option>Other</option>
        </select>
        <button class="bsm p" onclick="openVendorModal()">&#43; Add Vendor</button>
      </div>
    </div>
    <input type="text" id="vendor-search" class="fi" style="margin-bottom:16px;max-width:400px;" placeholder="Search vendors by name, contact, category...">
    <div class="vendor-grid" id="vendor-grid"></div>
  </div>
</div>

<!-- ══════════════════ PAGE: DOCUMENTS ══════════════════ -->
<div id="page-documents" class="page">
  <div style="padding:20px 24px;">
    <div class="sec-hdr">
      <div>
        <h2>&#128193; Document Hub</h2>
        <p>Policies, forms, contracts, licenses and manuals</p>
      </div>
      <div style="display:flex;gap:8px;align-items:center;">
        <select id="doc-cat-filter" class="ssort" style="font-size:12px;">
          <option value="all">All Folders</option>
          <option>HR Policies</option><option>Clinical Forms</option><option>Consent Forms</option>
          <option>Audit Files</option><option>Vendor Contracts</option><option>Government Licenses</option><option>Training Manuals</option>
        </select>
        <button class="bsm p" onclick="openDocModal()">&#43; Add Document</button>
      </div>
    </div>
    <input type="text" id="doc-search" class="fi" style="margin-bottom:16px;max-width:400px;" placeholder="Search documents by title, category, owner...">
    <div class="doc-grid" id="doc-grid"></div>
  </div>
</div>

<!-- ══════════════════ PAGE: CREDENTIALS ══════════════════ -->
<div id="page-credentials" class="page">
  <!-- Locked State -->
  <div class="vault-locked" id="vault-lock-screen">
    <div class="vault-ico">&#128274;</div>
    <h3>Credential Vault</h3>
    <p>Enter the 4-digit admin PIN to access system credentials</p>
    <div class="pin-input-wrap">
      <input type="password" class="pin-digit" id="pin-0" maxlength="1" pattern="[0-9]" inputmode="numeric" oninput="pinInput(0)" onkeydown="pinKey(event,0)">
      <input type="password" class="pin-digit" id="pin-1" maxlength="1" pattern="[0-9]" inputmode="numeric" oninput="pinInput(1)" onkeydown="pinKey(event,1)">
      <input type="password" class="pin-digit" id="pin-2" maxlength="1" pattern="[0-9]" inputmode="numeric" oninput="pinInput(2)" onkeydown="pinKey(event,2)">
      <input type="password" class="pin-digit" id="pin-3" maxlength="1" pattern="[0-9]" inputmode="numeric" oninput="pinInput(3)" onkeydown="pinKey(event,3)">
    </div>
    <div id="pin-error" style="color:var(--red-t);font-size:12px;margin-bottom:12px;display:none;">Incorrect PIN. Try again.</div>
    <button class="btn p" onclick="checkPin()">Unlock Vault</button>
    <p style="font-size:10.5px;color:var(--t3);margin-top:12px;">Default PIN: 1234 (change in Admin panel)</p>
  </div>
  <!-- Unlocked State -->
  <div class="vault-unlocked" id="vault-unlock-screen">
    <div style="padding:16px 24px;background:var(--jade-xlight);border-bottom:1px solid rgba(45,106,79,.15);display:flex;align-items:center;justify-content:space-between;">
      <div style="display:flex;align-items:center;gap:8px;">
        <span style="font-size:16px;">&#128275;</span>
        <span style="font-weight:600;color:var(--jade-dark);font-size:14px;">Vault Unlocked</span>
        <span style="font-size:11px;color:var(--t3);">Admin access active</span>
      </div>
      <div style="display:flex;gap:8px;">
        <button class="bsm p" onclick="openCredModal()">&#43; Add Credential</button>
        <button class="bsm warn" onclick="lockVault()">&#128274; Lock Vault</button>
      </div>
    </div>
    <div class="cred-vault-grid" id="cred-vault-grid"></div>
  </div>
</div>

<!-- ══════════════════ PAGE: ADMIN ══════════════════ -->
<div id="page-admin" class="page">
  <div class="admin-section">
    <div class="sec-hdr">
      <div>
        <h2>&#9881;&#65039; Admin Panel</h2>
        <p>Manage portal data, settings &amp; admin PIN</p>
      </div>
    </div>
    <div class="admin-group">
      <h3>&#128202; Portal Statistics</h3>
      <div class="admin-row">
        <div class="admin-stat"><div class="admin-stat-val" id="adm-docs">0</div><div class="admin-stat-label">Doctors</div></div>
        <div class="admin-stat"><div class="admin-stat-val" id="adm-staff">0</div><div class="admin-stat-label">Staff</div></div>
        <div class="admin-stat"><div class="admin-stat-val" id="adm-sops">0</div><div class="admin-stat-label">SOPs</div></div>
        <div class="admin-stat"><div class="admin-stat-val" id="adm-vendors">0</div><div class="admin-stat-label">Vendors</div></div>
        <div class="admin-stat"><div class="admin-stat-val" id="adm-docsf">0</div><div class="admin-stat-label">Documents</div></div>
        <div class="admin-stat"><div class="admin-stat-val" id="adm-creds">0</div><div class="admin-stat-label">Credentials</div></div>
      </div>
    </div>
    <div class="admin-group">
      <h3>&#128275; Admin PIN Settings</h3>
      <div style="display:flex;gap:10px;align-items:flex-end;flex-wrap:wrap;">
        <div class="fg" style="margin:0;">
          <label class="fl">New PIN (4 digits)</label>
          <input type="password" class="fi" id="new-pin-input" maxlength="4" pattern="[0-9]{4}" inputmode="numeric" placeholder="Enter new PIN" style="width:180px;">
        </div>
        <button class="btn p" onclick="changePIN()">Update PIN</button>
      </div>
    </div>
    <div class="admin-group">
      <h3>&#128193; Data Management</h3>
      <div style="display:flex;gap:10px;flex-wrap:wrap;">
        <button class="btn" onclick="exportData()">&#128229; Export All Data (JSON)</button>
        <button class="btn" onclick="document.getElementById('import-file').click()">&#128228; Import Data (JSON)</button>
        <input type="file" id="import-file" accept=".json" style="display:none" onchange="importData(event)">
        <button class="btn d" onclick="if(confirm('Reset ALL data? This cannot be undone.'))resetData()">&#128465; Reset All Data</button>
      </div>
    </div>
    <div class="admin-group">
      <h3>&#128196; Admin Mode</h3>
      <p style="font-size:12.5px;color:var(--t2);margin-bottom:10px;">Toggle Admin Mode from the top bar to enable editing on all cards. When active, edit icons appear throughout the portal.</p>
      <button class="btn" id="admin-mode-btn-inline" onclick="toggleAdminMode()">&#128274; Enable Admin Mode</button>
    </div>
    <div class="admin-group">
      <h3>&#128736; Data Schema</h3>
      <div class="admin-schema">{
  title: '', category: '', owner: '',
  phone: '', tags: [], notes: '',
  documents: [], credentials: {}, updated: ''
}</div>
    </div>
  </div>
</div>

<!-- FAB -->
<button class="fab" id="fab-btn" onclick="toggleFabMenu()">&#43; Add New &#9660;</button>
<div class="fab-menu" id="fab-menu">
  <button class="fab-item" onclick="openSopModal();closeFabMenu()">&#128196; Add SOP</button>
  <button class="fab-item" onclick="openDirModal();closeFabMenu()">&#129657; Add Doctor</button>
  <button class="fab-item" onclick="openStaffModal();closeFabMenu()">&#128101; Add Staff</button>
  <button class="fab-item" onclick="openVendorModal();closeFabMenu()">&#128230; Add Vendor</button>
  <button class="fab-item" onclick="openDocModal();closeFabMenu()">&#128193; Add Document</button>
  <button class="fab-item" onclick="goTab('credentials');closeFabMenu()">&#128274; Add Credential</button>
</div>

<!-- ══════════════════ MODALS ══════════════════ -->

<!-- MODAL: SOP -->
<div class="overlay" id="sop-overlay">
  <div class="modal" style="width:600px;">
    <h2 id="sop-modal-title">Add SOP</h2>
    <div class="fr">
      <div class="fg"><label class="fl">Title</label><input type="text" class="fi" id="sop-title" placeholder="SOP Title..."></div>
      <div class="fg"><label class="fl">Department</label>
        <select class="fi" id="sop-dept"><option>Front Desk</option><option>Billing</option><option>Lab</option><option>Radiology</option><option>Pharmacy</option><option>Nursing</option><option>Admin</option></select>
      </div>
    </div>
    <div class="fr">
      <div class="fg"><label class="fl">Owner</label><input type="text" class="fi" id="sop-owner" placeholder="e.g. Reception Head"></div>
      <div class="fg"><label class="fl">Version</label><input type="text" class="fi" id="sop-version" placeholder="e.g. v1.0"></div>
    </div>
    <div class="fg"><label class="fl">Description</label><textarea class="fi" id="sop-desc" rows="2" placeholder="Brief description of this SOP..."></textarea></div>
    <div class="fg"><label class="fl">Escalation Contact</label><input type="text" class="fi" id="sop-escalation" placeholder="e.g. Reception Head or 9505900500"></div>
    <div class="fg">
      <label class="fl">Steps</label>
      <div class="sop-steps-editor" id="sop-steps-editor"></div>
      <button class="btn" onclick="addSopStep()" style="margin-top:6px;font-size:11.5px;">&#43; Add Step</button>
    </div>
    <div class="mact">
      <button class="btn" id="sop-del-btn" style="display:none;background:var(--red-bg);color:var(--red-t);border-color:#E24B4A;" onclick="deleteSop()">&#128465; Delete</button>
      <button class="btn" onclick="closeSopModal()">Cancel</button>
      <button class="btn p" onclick="saveSop()">Save SOP</button>
    </div>
  </div>
</div>

<!-- MODAL: DIRECTORY ENTRY -->
<div class="overlay" id="dir-overlay">
  <div class="modal" style="width:580px;">
    <h2 id="dir-modal-title">Add Entry</h2>
    <div class="modal-tabs">
      <button class="mtab active" data-mtab="basic">Basic Info</button>
      <button class="mtab" data-mtab="contact">Contact</button>
      <button class="mtab" data-mtab="credentials">&#128274; Credentials</button>
    </div>
    <div class="mtab-pane active" id="mt-basic">
      <div class="fr">
        <div class="fg"><label class="fl">Category</label>
          <select class="fi" id="d-cat">
            <option value="doctor">Doctor</option><option value="specialist">Specialist (Visiting)</option>
            <option value="service">Service / Dept</option><option value="lab">Lab / Diagnostics</option><option value="info">Clinic Info</option>
          </select>
        </div>
        <div class="fg"><label class="fl">Availability</label>
          <select class="fi" id="d-avail"><option value="yes">Available</option><option value="partial">Visiting / Scheduled</option></select>
        </div>
      </div>
      <div class="fg"><label class="fl">Full Name / Title</label><input type="text" class="fi" id="d-name" placeholder="Dr. / Service name"></div>
      <div class="fr">
        <div class="fg"><label class="fl">Department / Specialty</label><input type="text" class="fi" id="d-dept" placeholder="e.g. Cardiology"></div>
        <div class="fg"><label class="fl">Sub-title / Qualification</label><input type="text" class="fi" id="d-sub" placeholder="e.g. MBBS, MD Cardiology"></div>
      </div>
      <div class="fg"><label class="fl">Description</label><textarea class="fi" id="d-desc" rows="3" placeholder="Specialization, services, notes..."></textarea></div>
      <div class="fg"><label class="fl">Tags (comma separated)</label><input type="text" class="fi" id="d-tags" placeholder="e.g. cardiology, on-call, visiting"></div>
      <div class="fg"><label class="fl">Profile URL (optional)</label><input type="text" class="fi" id="d-url" placeholder="https://jadeclinics.in/doctor/..."></div>
    </div>
    <div class="mtab-pane" id="mt-contact">
      <div class="fr">
        <div class="fg"><label class="fl">Primary Phone</label><input type="text" class="fi" id="d-phone" placeholder="9505900500"></div>
        <div class="fg"><label class="fl">Email</label><input type="email" class="fi" id="d-email" placeholder="name@jadeclinics.in"></div>
      </div>
      <div class="fr">
        <div class="fg"><label class="fl">Timing / Hours</label><input type="text" class="fi" id="d-timing" placeholder="Mon–Sat 10AM–9PM"></div>
        <div class="fg"><label class="fl">Room / Location</label><input type="text" class="fi" id="d-loc" placeholder="OPD Room 104, 2nd Floor"></div>
      </div>
      <div class="fg"><label class="fl">WhatsApp Number (if diff)</label><input type="text" class="fi" id="d-wa" placeholder="9281430500"></div>
    </div>
    <div class="mtab-pane" id="mt-credentials">
      <div class="cred-section">
        <p style="font-size:11.5px;color:var(--jade-dark);margin-bottom:12px;">&#128274; Credentials are visible only within this portal.</p>
        <div class="fg"><label class="fl">HIS / EMR Login ID</label><input type="text" class="fi" id="d-his-id" placeholder="his_username"></div>
        <div class="fg"><label class="fl">HIS / EMR Password</label><input type="password" class="fi" id="d-his-pw" placeholder="••••••••"></div>
        <div class="fg"><label class="fl">PACS / Radiology Login</label><input type="text" class="fi" id="d-pacs" placeholder="pacs_username / ID"></div>
        <div class="fg"><label class="fl">Lab System Login</label><input type="text" class="fi" id="d-lab-cred" placeholder="lab_username"></div>
        <div class="fg"><label class="fl">Other Software / Notes</label><textarea class="fi" id="d-other-cred" rows="2" placeholder="e.g. Zoom ID: 1234, Billing code: DR001"></textarea></div>
      </div>
    </div>
    <div class="mact">
      <button class="btn" id="dir-del-btn" onclick="deleteEntry()" style="display:none;background:var(--red-bg);color:var(--red-t);border-color:#E24B4A;">&#128465; Delete</button>
      <button class="btn" onclick="closeDirModal()">Cancel</button>
      <button class="btn p" onclick="saveDirEntry()">Save Entry</button>
    </div>
  </div>
</div>

<!-- MODAL: STAFF -->
<div class="overlay" id="staff-overlay">
  <div class="modal">
    <h2 id="staff-modal-title">Add Staff Member</h2>
    <div class="fr">
      <div class="fg"><label class="fl">Full Name</label><input type="text" class="fi" id="s-name" placeholder="Staff name"></div>
      <div class="fg"><label class="fl">Role / Designation</label><input type="text" class="fi" id="s-role" placeholder="e.g. Head Nurse, Receptionist"></div>
    </div>
    <div class="fr">
      <div class="fg"><label class="fl">Department</label>
        <select class="fi" id="s-dept">
          <option>Reception</option><option>Nursing</option><option>Lab</option><option>Pharmacy</option>
          <option>Radiology</option><option>Admin</option><option>Housekeeping</option><option>IT</option><option>Physiotherapy</option><option>Other</option>
        </select>
      </div>
      <div class="fg"><label class="fl">Shift</label>
        <select class="fi" id="s-shift"><option value="Morning">Morning (7AM–3PM)</option><option value="Evening">Evening (3PM–11PM)</option><option value="Night">Night (11PM–7AM)</option><option value="General">General</option></select>
      </div>
    </div>
    <div class="fr">
      <div class="fg"><label class="fl">Phone</label><input type="text" class="fi" id="s-phone" placeholder="9XXXXXXXXX"></div>
      <div class="fg"><label class="fl">Email</label><input type="email" class="fi" id="s-email" placeholder="staff@jadeclinics.in"></div>
    </div>
    <div class="fg"><label class="fl">Backup Person</label><input type="text" class="fi" id="s-backup" placeholder="Name of backup staff"></div>
    <div class="fg"><label class="fl">Responsibilities</label><textarea class="fi" id="s-responsibilities" rows="2" placeholder="Key responsibilities..."></textarea></div>
    <div class="fg"><label class="fl">Notes</label><textarea class="fi" id="s-notes" rows="2" placeholder="Emergency contact, skills..."></textarea></div>
    <hr class="sep">
    <div class="cred-section">
      <div class="fl" style="color:var(--jade-dark);margin-bottom:10px;">&#128274; System Credentials (internal only)</div>
      <div class="fr">
        <div class="fg"><label class="fl">Login ID / Username</label><input type="text" class="fi" id="s-login" placeholder="staff_username"></div>
        <div class="fg"><label class="fl">System Password</label><input type="password" class="fi" id="s-pw" placeholder="••••••••"></div>
      </div>
      <div class="fg"><label class="fl">Other Access / Notes</label><input type="text" class="fi" id="s-access" placeholder="e.g. Billing access, Lab reader only"></div>
    </div>
    <div class="mact">
      <button class="btn" id="staff-del-btn" style="display:none;background:var(--red-bg);color:var(--red-t);border-color:#E24B4A;" onclick="deleteStaff()">&#128465; Delete</button>
      <button class="btn" onclick="closeStaffModal()">Cancel</button>
      <button class="btn p" onclick="saveStaff()">Save</button>
    </div>
  </div>
</div>

<!-- MODAL: VENDOR -->
<div class="overlay" id="vendor-overlay">
  <div class="modal">
    <h2 id="vendor-modal-title">Add Vendor</h2>
    <div class="fr">
      <div class="fg"><label class="fl">Vendor Name</label><input type="text" class="fi" id="v-name" placeholder="Vendor / Company name"></div>
      <div class="fg"><label class="fl">Category</label>
        <select class="fi" id="v-cat">
          <option>Medical Vendor</option><option>Diagnostics Partner</option><option>Pharmacy Supplier</option>
          <option>IT Support</option><option>Internet/Telecom</option><option>Biomedical</option><option>Housekeeping</option><option>Printer/Office</option><option>Other</option>
        </select>
      </div>
    </div>
    <div class="fr">
      <div class="fg"><label class="fl">Contact Person</label><input type="text" class="fi" id="v-contact" placeholder="Person name"></div>
      <div class="fg"><label class="fl">Phone</label><input type="text" class="fi" id="v-phone" placeholder="9XXXXXXXXX"></div>
    </div>
    <div class="fr">
      <div class="fg"><label class="fl">Alternate Number</label><input type="text" class="fi" id="v-phone2" placeholder="Optional"></div>
      <div class="fg"><label class="fl">Email</label><input type="email" class="fi" id="v-email" placeholder="vendor@example.com"></div>
    </div>
    <div class="fr">
      <div class="fg"><label class="fl">Support Hours</label><input type="text" class="fi" id="v-hours" placeholder="e.g. 9AM–6PM Mon–Sat"></div>
      <div class="fg"><label class="fl">SLA</label><input type="text" class="fi" id="v-sla" placeholder="e.g. 4-hour response"></div>
    </div>
    <div class="fg"><label class="fl">Notes</label><textarea class="fi" id="v-notes" rows="2" placeholder="Contract notes, special terms..."></textarea></div>
    <div class="mact">
      <button class="btn" id="vendor-del-btn" style="display:none;background:var(--red-bg);color:var(--red-t);border-color:#E24B4A;" onclick="deleteVendor()">&#128465; Delete</button>
      <button class="btn" onclick="closeVendorModal()">Cancel</button>
      <button class="btn p" onclick="saveVendor()">Save Vendor</button>
    </div>
  </div>
</div>

<!-- MODAL: DOCUMENT -->
<div class="overlay" id="doc-overlay">
  <div class="modal">
    <h2 id="doc-modal-title">Add Document</h2>
    <div class="fr">
      <div class="fg"><label class="fl">Title</label><input type="text" class="fi" id="doc-title" placeholder="Document title"></div>
      <div class="fg"><label class="fl">Category / Folder</label>
        <select class="fi" id="doc-cat">
          <option>HR Policies</option><option>Clinical Forms</option><option>Consent Forms</option>
          <option>Audit Files</option><option>Vendor Contracts</option><option>Government Licenses</option><option>Training Manuals</option>
        </select>
      </div>
    </div>
    <div class="fr">
      <div class="fg"><label class="fl">Version</label><input type="text" class="fi" id="doc-version" placeholder="e.g. v2.1"></div>
      <div class="fg"><label class="fl">Owner</label><input type="text" class="fi" id="doc-owner" placeholder="Department / Person"></div>
    </div>
    <div class="fg"><label class="fl">Document URL / Link</label><input type="url" class="fi" id="doc-url" placeholder="https://drive.google.com/..."></div>
    <div class="fg"><label class="fl">Notes</label><textarea class="fi" id="doc-notes" rows="2" placeholder="Description, usage notes..."></textarea></div>
    <div class="mact">
      <button class="btn" id="doc-del-btn" style="display:none;background:var(--red-bg);color:var(--red-t);border-color:#E24B4A;" onclick="deleteDoc()">&#128465; Delete</button>
      <button class="btn" onclick="closeDocModal()">Cancel</button>
      <button class="btn p" onclick="saveDoc()">Save Document</button>
    </div>
  </div>
</div>

<!-- MODAL: CREDENTIAL (Vault) -->
<div class="overlay" id="cred-overlay">
  <div class="modal">
    <h2 id="cred-modal-title">Add Credential</h2>
    <div class="fr">
      <div class="fg"><label class="fl">System Name</label><input type="text" class="fi" id="cr-system" placeholder="e.g. HIS, PACS, Router"></div>
      <div class="fg"><label class="fl">Type</label>
        <select class="fi" id="cr-type">
          <option>HIS Login</option><option>PACS</option><option>LIS</option><option>Website Login</option>
          <option>WhatsApp API</option><option>Billing Portal</option><option>Router</option><option>Printer</option><option>Other</option>
        </select>
      </div>
    </div>
    <div class="fg"><label class="fl">Username / Login</label><input type="text" class="fi" id="cr-user" placeholder="username@system"></div>
    <div class="fg" style="position:relative;">
      <label class="fl">Password</label>
      <input type="password" class="fi" id="cr-pass" placeholder="••••••••">
      <button onclick="togglePwVis('cr-pass',this)" style="position:absolute;right:10px;top:26px;background:none;border:none;cursor:pointer;font-size:15px;color:var(--t3);">&#128065;</button>
    </div>
    <div class="fg"><label class="fl">Owner / Department</label><input type="text" class="fi" id="cr-owner" placeholder="Admin / IT"></div>
    <div class="fg"><label class="fl">Notes</label><input type="text" class="fi" id="cr-notes" placeholder="Access level, URL, notes..."></div>
    <div class="mact">
      <button class="btn" id="cred-del-btn" style="display:none;background:var(--red-bg);color:var(--red-t);border-color:#E24B4A;" onclick="deleteCred()">&#128465; Delete</button>
      <button class="btn" onclick="closeCredModal()">Cancel</button>
      <button class="btn p" onclick="saveCred()">Save Credential</button>
    </div>
  </div>
</div>

<!-- TOAST -->
<div id="_toast" style="position:fixed;bottom:70px;left:50%;transform:translateX(-50%);background:#1B4332;color:#fff;padding:7px 16px;border-radius:8px;font-size:12px;z-index:999;opacity:0;transition:opacity .2s;white-space:nowrap;pointer-events:none;"></div>

<script>
// ═══════════════════════════════════════════
//  STATE
// ═══════════════════════════════════════════
const STORE = {
  dir:   loadLS('jc_dir')     || getDefaultDir(),
  staff: loadLS('jc_staff')   || getDefaultStaff(),
  sops:  loadLS('jc_sops')    || getDefaultSops(),
  vendors: loadLS('jc_vendors') || getDefaultVendors(),
  docs:  loadLS('jc_docs')    || getDefaultDocs(),
  creds: loadLS('jc_creds')   || getDefaultCreds(),
};
let ADMIN_PIN = loadLS('jc_pin') || '1234';
let adminMode = false;
let vaultOpen = false;

function loadLS(k){try{const d=localStorage.getItem(k);return d?JSON.parse(d):null;}catch(e){return null;}}
function saveLS(k,v){try{localStorage.setItem(k,JSON.stringify(v));}catch(e){}}
function save(){
  saveLS('jc_dir',STORE.dir);saveLS('jc_staff',STORE.staff);
  saveLS('jc_sops',STORE.sops);saveLS('jc_vendors',STORE.vendors);
  saveLS('jc_docs',STORE.docs);saveLS('jc_creds',STORE.creds);
  saveLS('jc_pin',ADMIN_PIN);
  updateStats();
}
function uid(){return Date.now()+'_'+Math.random().toString(36).slice(2,7);}

// ═══════════════════════════════════════════
//  DEFAULT DATA
// ═══════════════════════════════════════════
function getDefaultDir(){return[
  {id:'d1',cat:'doctor',name:'Dr. Nikhila Juvvadi',dept:'Internal Medicine',sub:'Consultant – Internal Medicine & General Physician',desc:'Board-certified internist handling a broad spectrum of adult health issues. Co-founder of Jade Clinics.',phone:'9505900500',email:'info@jadeclinics.in',wa:'9281430500',avail:'yes',timing:'Mon–Sat, 10AM–9PM',loc:'Jade Clinics, 3rd Floor, Kokapet',tags:['internal medicine','general physician','adult care'],url:'https://jadeclinics.in/doctor/dr-nikhila-juvvadi/',col:'#378ADD',ini:'NJ',cred:{hisId:'',hisPw:'',pacs:'',labCred:'',other:''}},
  {id:'d2',cat:'doctor',name:'Dr. Rithima Juvvadi',dept:'General Medicine',sub:'Consultant – General Medicine & General Physician',desc:'General physician providing primary care, chronic disease management, and preventive healthcare.',phone:'9505900500',email:'info@jadeclinics.in',wa:'',avail:'yes',timing:'Mon–Sat, 10AM–9PM',loc:'Jade Clinics, Kokapet',tags:['general medicine','primary care'],url:'https://jadeclinics.in/doctor/dr-rithima-juvvadi-general-physician-in-kokapet-hyderabad/',col:'#1D9E75',ini:'RJ',cred:{hisId:'',hisPw:'',pacs:'',labCred:'',other:''}},
  {id:'d3',cat:'doctor',name:'Dr. Nainika Juvvadi',dept:'Radiology',sub:'Radiologist – Ultrasound, X-Ray & Diagnostics',desc:'Provides comprehensive radiology services including ultrasound and X-ray at competitive rates.',phone:'9505900500',email:'info@jadeclinics.in',wa:'',avail:'yes',timing:'Mon–Sat, 10AM–9PM',loc:'Radiology Dept, Jade Clinics',tags:['radiology','ultrasound','xray','imaging'],url:'https://jadeclinics.in/doctor/dr-nainika-juvvadi-radiologist-in-kokapet-hyderabad/',col:'#7F77DD',ini:'NaJ',cred:{hisId:'',hisPw:'',pacs:'',labCred:'',other:''}},
  {id:'d4',cat:'doctor',name:'Dr. SriNayan Katari',dept:'Nephrology',sub:'Nephrologist – Kidney & Renal Care',desc:'Dedicated to treating kidney-related medical issues including CKD, dialysis management, and renal hypertension.',phone:'9505900500',email:'info@jadeclinics.in',wa:'',avail:'yes',timing:'Mon–Sat, 10AM–9PM',loc:'Jade Clinics, Kokapet',tags:['nephrology','kidney','renal','ckd'],url:'https://jadeclinics.in/doctor/dr-srinayan-katari-nephrologist-in-kokapet-hyderabad/',col:'#D85A30',ini:'SK',cred:{hisId:'',hisPw:'',pacs:'',labCred:'',other:''}},
  {id:'d5',cat:'doctor',name:'Dr. Arun Reddy Mallu',dept:'Orthopaedics',sub:'Orthopaedic Surgeon',desc:'Specializes in musculoskeletal health, fractures, joint issues, and orthopaedic surgeries.',phone:'9505900500',email:'info@jadeclinics.in',wa:'',avail:'yes',timing:'Mon–Sat, 10AM–9PM',loc:'Jade Clinics, Kokapet',tags:['orthopaedics','bones','joints','surgery'],url:'https://jadeclinics.in/doctor/dr-arun-reddy-mallu-orthopedic-doctor-in-kokapet-hyderabad/',col:'#1D9E75',ini:'AM',cred:{hisId:'',hisPw:'',pacs:'',labCred:'',other:''}},
  {id:'d6',cat:'doctor',name:'Dr. Kushal Donkada',dept:'ENT',sub:'ENT Specialist – Ear, Nose & Throat',desc:'Treats a variety of adult and paediatric ENT conditions. Known for compassionate and thorough care.',phone:'9505900500',email:'info@jadeclinics.in',wa:'',avail:'yes',timing:'Mon–Sat, 10AM–9PM',loc:'ENT Dept, Jade Clinics',tags:['ent','ear','nose','throat'],url:'https://jadeclinics.in/doctor/dr-kushal-ent-specialist-in-kokapet-hyderabad/',col:'#EF9F27',ini:'KD',cred:{hisId:'',hisPw:'',pacs:'',labCred:'',other:''}},
  {id:'d7',cat:'doctor',name:'Dr. Sravya Sadaram',dept:'Paediatrics',sub:'Paediatrician – Child Health Specialist',desc:'Expert in paediatric care, child development, vaccinations, and childhood illnesses.',phone:'9505900500',email:'info@jadeclinics.in',wa:'',avail:'yes',timing:'Mon–Sat, 10AM–9PM',loc:'Paediatrics Dept, Jade Clinics',tags:['paediatrics','children','vaccines'],url:'https://jadeclinics.in/doctor/dr-sravya-sadaram-pediatrician-in-kokapet-hyderabad/',col:'#E24B4A',ini:'SS',cred:{hisId:'',hisPw:'',pacs:'',labCred:'',other:''}},
  {id:'d8',cat:'doctor',name:'Dr. Avani Reddy K',dept:'OBG',sub:'Obstetrician & Gynaecologist',desc:'Specializes in women\'s health, obstetrics, high-risk pregnancies, and gynaecological procedures.',phone:'9505900500',email:'info@jadeclinics.in',wa:'',avail:'yes',timing:'Mon–Sat, 10AM–9PM',loc:'OBG Dept, Jade Clinics',tags:['obg','gynecology','pregnancy','women'],url:'https://jadeclinics.in/doctor/dr-avani-reddy-gynecologist-in-kokapet-hyderabad/',col:'#D4537E',ini:'AR',cred:{hisId:'',hisPw:'',pacs:'',labCred:'',other:''}},
  {id:'d9',cat:'doctor',name:'Dr. G. Avinash Reddy',dept:'Oncology',sub:'Oncologist – Cancer Care',desc:'Comprehensive oncology care covering diagnosis, treatment planning, and chemotherapy management.',phone:'9505900500',email:'info@jadeclinics.in',wa:'',avail:'partial',timing:'Scheduled – call to confirm',loc:'Jade Clinics, Kokapet',tags:['oncology','cancer'],url:'https://jadeclinics.in/doctor/dr-g-avinash-reddy-oncologist-in-kokapet-hyderabad/',col:'#888780',ini:'GA',cred:{hisId:'',hisPw:'',pacs:'',labCred:'',other:''}},
  {id:'d10',cat:'doctor',name:'Dr. C Sruthi Reddy',dept:'Neurology',sub:'Consultant Neurologist',desc:'Neurological care including stroke management, headache clinics, and neurological disorders.',phone:'9505900500',email:'info@jadeclinics.in',wa:'',avail:'partial',timing:'Scheduled – confirm via reception',loc:'Jade Clinics, Kokapet',tags:['neurology','stroke','brain'],url:'https://jadeclinics.in/doctor/dr-c-sruthi-reddy-consultant-neurologist-in-kokapet-hyderabad/',col:'#0F6E56',ini:'CSR',cred:{hisId:'',hisPw:'',pacs:'',labCred:'',other:''}},
  {id:'d11',cat:'doctor',name:'Dr. C V N Murthy',dept:'Cardiology',sub:'Cardiologist – Heart Care',desc:'Comprehensive heart care from urgent cardiac issues to chronic heart condition management.',phone:'9505900500',email:'info@jadeclinics.in',wa:'',avail:'partial',timing:'Scheduled – confirm via reception',loc:'Jade Clinics, Kokapet',tags:['cardiology','heart','cardiac','ecg'],url:'https://jadeclinics.in/doctor/dr-c-v-n-murthy-cardiologist-in-kokapet-hyderabad/',col:'#E24B4A',ini:'CM',cred:{hisId:'',hisPw:'',pacs:'',labCred:'',other:''}},
  {id:'d12',cat:'doctor',name:'Dr. Dasari Nishanth V',dept:'Pulmonology',sub:'Pulmonologist – Respiratory Health',desc:'Specialist in respiratory health, asthma, COPD, pulmonary fibrosis, and sleep disorders.',phone:'9505900500',email:'info@jadeclinics.in',wa:'',avail:'partial',timing:'Scheduled – confirm via reception',loc:'Jade Clinics, Kokapet',tags:['pulmonology','lungs','respiratory','asthma'],url:'https://jadeclinics.in/doctor/dr-nishanth-pulmonologist-in-kokapet-hyderabad/',col:'#378ADD',ini:'DN',cred:{hisId:'',hisPw:'',pacs:'',labCred:'',other:''}},
  {id:'d13',cat:'doctor',name:'Dr. P. Vamsi Krishna',dept:'Urology',sub:'Urologist',desc:'Expert in urological conditions, kidney stones, prostate issues, and urological surgeries.',phone:'9505900500',email:'info@jadeclinics.in',wa:'',avail:'partial',timing:'Scheduled – confirm via reception',loc:'Jade Clinics, Kokapet',tags:['urology','kidney stones','prostate'],url:'https://jadeclinics.in/doctor/dr-vamsi-krishna-urologist-in-kokapet-hyderabad/',col:'#7F77DD',ini:'PV',cred:{hisId:'',hisPw:'',pacs:'',labCred:'',other:''}},
  {id:'d14',cat:'specialist',name:'Dr. Kinnera Reddy S.V.',dept:'Plastic Surgery',sub:'Plastic & Reconstructive Surgeon (Visiting)',desc:'Visiting specialist for plastic and reconstructive surgery procedures.',phone:'9505900500',email:'info@jadeclinics.in',wa:'',avail:'partial',timing:'Visiting – call to schedule',loc:'Jade Clinics, Kokapet',tags:['plastic surgery','visiting'],url:'https://jadeclinics.in/doctor/dr-kinnera-reddy-s-v/',col:'#D4537E',ini:'KR',cred:{hisId:'',hisPw:'',pacs:'',labCred:'',other:''}},
  {id:'d15',cat:'specialist',name:'Dr. Krishna Reddy Thaduri',dept:'Endocrinology',sub:'Endocrinologist (Visiting)',desc:'Visiting specialist for diabetes, thyroid, hormonal imbalances, and metabolic conditions.',phone:'9505900500',email:'info@jadeclinics.in',wa:'',avail:'partial',timing:'Visiting – call to schedule',loc:'Jade Clinics, Kokapet',tags:['endocrinology','diabetes','thyroid','visiting'],url:'https://jadeclinics.in/doctor/dr-krishna-reddy-thaduri/',col:'#D85A30',ini:'KRT',cred:{hisId:'',hisPw:'',pacs:'',labCred:'',other:''}},
  {id:'d16',cat:'specialist',name:'Dr. Charan Teja Koganti',dept:'Psychiatry',sub:'Psychiatrist (Visiting)',desc:'Visiting psychiatrist for mental health consultations, anxiety, depression, and psychiatric disorders.',phone:'9505900500',email:'info@jadeclinics.in',wa:'',avail:'partial',timing:'Visiting – call to schedule',loc:'Jade Clinics, Kokapet',tags:['psychiatry','mental health','visiting'],url:'https://jadeclinics.in/doctor/dr-charan-teja-koganti-psychiatrist-in-kokapet-hyderabad/',col:'#7F77DD',ini:'CTK',cred:{hisId:'',hisPw:'',pacs:'',labCred:'',other:''}},
  {id:'d17',cat:'specialist',name:'Sk Firzonia',dept:'Physiotherapy',sub:'Consultant Physiotherapist',desc:'Specialized physiotherapy for musculoskeletal issues, post-surgical rehab, sports injuries, and pain management.',phone:'9505900500',email:'info@jadeclinics.in',wa:'',avail:'yes',timing:'Mon–Sat, 10AM–9PM',loc:'Physiotherapy Dept, Jade Clinics',tags:['physiotherapy','rehabilitation','sports injury'],url:'https://jadeclinics.in/doctor/sk-firzonia-best-consultant-physiotherapist-in-kokapet-hyderabad/',col:'#1D9E75',ini:'SF',cred:{hisId:'',hisPw:'',pacs:'',labCred:'',other:''}},
  {id:'d18',cat:'specialist',name:'Prerna Reddy',dept:'Audiology',sub:'Audiologist & Speech Therapist',desc:'Premier audiology services including hearing assessments, hearing aids, and speech therapy.',phone:'9505900500',email:'info@jadeclinics.in',wa:'',avail:'yes',timing:'Mon–Sat, 10AM–9PM',loc:'Audiology Dept, Jade Clinics',tags:['audiology','hearing','speech therapy'],url:'https://jadeclinics.in/doctor/prerna-reddy-audiology-and-speech-therapist-in-kokapet-hyderabad/',col:'#EF9F27',ini:'PR',cred:{hisId:'',hisPw:'',pacs:'',labCred:'',other:''}},
  {id:'d19',cat:'specialist',name:'Soumya Kuthadi',dept:'Nutrition & Dietetics',sub:'Nutritionist & Dietitian',desc:'Personalized nutrition plans and evidence-based dietary guidance for optimal health.',phone:'9505900500',email:'info@jadeclinics.in',wa:'',avail:'yes',timing:'Mon–Sat, 10AM–9PM',loc:'Jade Clinics, Kokapet',tags:['nutrition','diet','dietitian'],url:'https://jadeclinics.in/doctor/soumya-kuthadi-nutritionist-in-kokapet-hyderabad/',col:'#639922',ini:'SK2',cred:{hisId:'',hisPw:'',pacs:'',labCred:'',other:''}},
  {id:'d20',cat:'service',name:'Ultrasound Services',dept:'Radiology',sub:'Diagnostic Ultrasound',desc:'Comprehensive ultrasound services at competitive rates.',phone:'9505900500',email:'info@jadeclinics.in',wa:'',avail:'yes',timing:'Mon–Sat 10AM–9PM',loc:'Radiology Dept',tags:['ultrasound','diagnostic','radiology'],url:'https://jadeclinics.in/best-ultrasound-services-in-kokapet-hyderabad/',col:'#7F77DD',ini:'US',cred:{hisId:'',hisPw:'',pacs:'',labCred:'',other:''}},
  {id:'d21',cat:'service',name:'X-Ray Services',dept:'Radiology',sub:'Digital X-Ray',desc:'High-quality digital X-ray for chest, bones, and other regions.',phone:'9505900500',email:'info@jadeclinics.in',wa:'',avail:'yes',timing:'Mon–Sat 10AM–9PM',loc:'Radiology Dept',tags:['xray','radiology','diagnostic'],url:'https://jadeclinics.in/best-x-ray-services-in-kokapet-hyderabad/',col:'#7F77DD',ini:'XR',cred:{hisId:'',hisPw:'',pacs:'',labCred:'',other:''}},
  {id:'d22',cat:'service',name:'In-House Pharmacy',dept:'Pharmacy',sub:'Retail & Prescription Pharmacy',desc:'Convenient in-house pharmacy to fill prescriptions following consultations.',phone:'9505900500',email:'info@jadeclinics.in',wa:'',avail:'yes',timing:'Mon–Sat 10AM–9PM',loc:'Pharmacy Counter, Jade Clinics',tags:['pharmacy','medicines','prescription','on-call'],url:'https://jadeclinics.in/',col:'#0F6E56',ini:'PH',cred:{hisId:'',hisPw:'',pacs:'',labCred:'',other:''}},
  {id:'d23',cat:'lab',name:'Lab Tests & Diagnostics',dept:'Diagnostics',sub:'Full-Range Pathology & Lab Services',desc:'Comprehensive lab tests including blood work, urine analysis, and specialized panels.',phone:'9505900500',email:'info@jadeclinics.in',wa:'',avail:'yes',timing:'Mon–Sat 7AM–9PM',loc:'Diagnostics Dept, Jade Clinics',tags:['lab','blood test','diagnostic','pathology'],url:'https://jadeclinics.in/lab-tests-and-diagnostics-in-kokapet-hyderabad/',col:'#D85A30',ini:'LB',cred:{hisId:'',hisPw:'',pacs:'',labCred:'',other:''}},
  {id:'d24',cat:'lab',name:'Home Sample Collection',dept:'Diagnostics',sub:'Doorstep Sample Collection – Homechecks',desc:'Convenient home health checkup. Sample collection at your doorstep.',phone:'9505900500',email:'info@jadeclinics.in',wa:'',avail:'yes',timing:'Mon–Sat 7AM–11AM',loc:'Kokapet & nearby Hyderabad',tags:['home collection','doorstep','on-call'],url:'https://jadeclinics.in/best-home-health-checkup-in-kokapet-hyderabad/',col:'#EF9F27',ini:'HM',cred:{hisId:'',hisPw:'',pacs:'',labCred:'',other:''}},
  {id:'d25',cat:'info',name:'Jade Clinics – HQ',dept:'Administration',sub:'Multi-Specialty Polyclinic, Kokapet',desc:'Premier polyclinic in Kokapet. Unit of Everwell Clinical Services LLP. 22+ specialities, advanced diagnostics.',phone:'9505900500',email:'info@jadeclinics.in',wa:'9281430500',avail:'yes',timing:'Mon–Sat 10AM–9PM, Sun 11AM–1PM',loc:'3rd Floor, KFC Building, MN CRUX, Kokapet, Hyderabad 500075',tags:['admin','clinic info','appointment'],url:'https://jadeclinics.in/about-us/',col:'#2D6A4F',ini:'JC',cred:{hisId:'',hisPw:'',pacs:'',labCred:'',other:''}},
];}

function getDefaultStaff(){return[
  {id:'s1',name:'Receptionist Team',role:'Front Desk / Reception',dept:'Reception',shift:'General',phone:'9505900500',email:'reception@jadeclinics.in',backup:'Supervisor on Duty',responsibilities:'Patient registration, appointment booking, call handling, follow-ups, queue management',notes:'Primary contact for all patient registration, appointments, and walk-ins.',login:'',pw:'',access:'HIS Portal – Registration Module'},
  {id:'s2',name:'Lab Team',role:'Lab Technician',dept:'Lab',shift:'Morning',phone:'9505900500',email:'lab@jadeclinics.in',backup:'Lab Supervisor',responsibilities:'Sample collection, report processing, lab test coordination, critical value escalation',notes:'Handles all sample collection, processing, and lab test coordination.',login:'',pw:'',access:'LIS – Lab Information System'},
  {id:'s3',name:'Billing Team',role:'Billing Executive',dept:'Admin',shift:'General',phone:'9505900500',email:'billing@jadeclinics.in',backup:'Finance Manager',responsibilities:'Cash collection, daily tally, correction process, refund workflow, billing audit',notes:'Manages all billing, receipts and daily cash reconciliation.',login:'',pw:'',access:'Billing Portal'},
];}

function getDefaultSops(){return[
  {id:'sop1',title:'Patient Registration',dept:'Front Desk',owner:'Reception Head',version:'v1.2',desc:'End-to-end workflow for registering a new patient at the front desk.',escalation:'Reception Head / 9505900500',steps:['Greet patient and collect photo ID','Search for existing records in HIS system','If new patient, create a fresh profile with complete details','Assign the correct doctor and print the token slip','Guide patient to the waiting area and explain expected wait time','Update call log and appointment tracker'],updated:'2025-01-15'},
  {id:'sop2',title:'Cash Collection & Daily Tally',dept:'Billing',owner:'Billing Head',version:'v1.1',desc:'Standard process for cash handling and end-of-day reconciliation.',escalation:'Finance Manager',steps:['Collect payment and issue printed receipt from billing system','Log every transaction in the billing portal immediately','At end of day, generate the daily tally report from system','Cross-verify physical cash with the digital tally','Report any discrepancy immediately to the Finance Manager','Submit daily tally report to Admin by 9PM'],updated:'2025-01-10'},
  {id:'sop3',title:'Lab Sample Collection',dept:'Lab',owner:'Lab Supervisor',version:'v1.0',desc:'Protocol for collecting, labelling, and dispatching patient samples.',escalation:'Lab Supervisor / 9505900500',steps:['Verify patient ID and test requisition form','Label sample tubes with patient ID and test code','Collect sample following standard precautions','Log sample in LIS immediately after collection','Dispatch sample to processing and note timestamp','Notify patient of expected report time'],updated:'2025-01-08'},
  {id:'sop4',title:'Radiology Scan Booking',dept:'Radiology',owner:'Radiology Head',version:'v1.0',desc:'Booking and scheduling process for ultrasound and X-ray scans.',escalation:'Radiology Department Head',steps:['Receive referral/request from doctor or reception','Check availability in the radiology schedule','Register patient in PACS system','Confirm appointment and send reminder via WhatsApp/call','Prepare room and equipment before patient arrival','After scan, ensure report is dispatched within SLA'],updated:'2025-01-05'},
  {id:'sop5',title:'No-Show / Appointment Follow-up',dept:'Front Desk',owner:'Reception Head',version:'v1.0',desc:'Steps to handle missed appointments and patient follow-up.',escalation:'Reception Head',steps:['Identify no-show patients from the day\'s appointment list','Call patient within 30 minutes of missed slot','Offer to reschedule and note reason for no-show','Update appointment status in HIS system','Escalate if patient is a critical case to the concerned doctor'],updated:'2025-01-12'},
  {id:'sop6',title:'Refund Process',dept:'Billing',owner:'Billing Head',version:'v1.0',desc:'Procedure for processing patient refund requests.',escalation:'Finance Manager / Admin Head',steps:['Verify original billing receipt and refund eligibility','Get written refund request from patient','Obtain department head approval for refund','Process refund via original payment mode within 24 hours','Issue refund receipt and update billing records','Log refund in daily report'],updated:'2025-01-11'},
];}

function getDefaultVendors(){return[
  {id:'v1',name:'XRAY & Radiology Supplies Co.',cat:'Medical Vendor',contact:'Mr. Ravi Kumar',phone:'9849000001',phone2:'040-23456789',email:'ravi@xraysupplies.com',hours:'9AM–6PM Mon–Sat',sla:'24-hour delivery',notes:'Primary supplier for radiology consumables and film.',updated:'2025-01-01'},
  {id:'v2',name:'MedLab Diagnostics',cat:'Diagnostics Partner',contact:'Ms. Priya Sharma',phone:'9849000002',phone2:'',email:'priya@medlab.in',hours:'7AM–8PM',sla:'STAT reports in 2 hours',notes:'Partner lab for outsourced tests not done in-house.',updated:'2025-01-01'},
  {id:'v3',name:'Airtel Business',cat:'Internet/Telecom',contact:'Airtel Support',phone:'121',phone2:'9849000003',email:'business@airtel.com',hours:'24x7 helpline',sla:'4-hour resolution for critical issues',notes:'Primary internet and phone line provider. Account #JC-ART-2024.',updated:'2025-01-01'},
  {id:'v4',name:'IT Solutions Hyderabad',cat:'IT Support',contact:'Mr. Suresh IT',phone:'9849000004',phone2:'',email:'support@itsolutions.in',hours:'9AM–7PM Mon–Sat',sla:'2-hour on-site response',notes:'Handles computer issues, printer repairs, network troubleshooting.',updated:'2025-01-01'},
  {id:'v5',name:'Clean Care Housekeeping',cat:'Housekeeping',contact:'Mr. Iqbal Manager',phone:'9849000005',phone2:'',email:'cleancare@example.com',hours:'7AM–9PM Daily',sla:'Immediate response during clinic hours',notes:'Daily cleaning, biomedical waste pickup, and sanitization.',updated:'2025-01-01'},
];}

function getDefaultDocs(){return[
  {id:'doc1',title:'Staff Leave Policy 2025',cat:'HR Policies',version:'v2.0',owner:'HR Department',url:'',notes:'Updated annual and sick leave entitlements for all staff.',updated:'2025-01-01'},
  {id:'doc2',title:'Patient Consent Form – General',cat:'Consent Forms',version:'v1.3',owner:'Medical Director',url:'',notes:'Standard consent form for all OPD consultations.',updated:'2024-12-01'},
  {id:'doc3',title:'Laboratory SOP Manual',cat:'Training Manuals',version:'v1.0',owner:'Lab Supervisor',url:'',notes:'Complete reference manual for lab operations.',updated:'2024-11-15'},
  {id:'doc4',title:'Fire Safety & Evacuation Plan',cat:'Government Licenses',version:'v1.0',owner:'Admin',url:'',notes:'Approved by Fire Department. Display at all exits.',updated:'2024-10-01'},
];}

function getDefaultCreds(){return[
  {id:'cr1',system:'HIS – Hospital Information System',type:'HIS Login',user:'jadeclinics_admin',pass:'',owner:'Admin',notes:'Main HIS portal. URL: his.jadeclinics.in',updated:'2025-01-01'},
  {id:'cr2',system:'PACS – Radiology System',type:'PACS',user:'pacs_radiology',pass:'',owner:'Radiology',notes:'PACS for radiology reports and imaging.',updated:'2025-01-01'},
];}

// ═══════════════════════════════════════════
//  UTILITY
// ═══════════════════════════════════════════
function getAvStyle(col){
  const m={'#378ADD':{bg:'#E6F1FB',fg:'#0C447C'},'#1D9E75':{bg:'#E1F5EE',fg:'#04342C'},'#7F77DD':{bg:'#EEEDFE',fg:'#3C3489'},'#D85A30':{bg:'#FAECE7',fg:'#7A2E18'},'#EF9F27':{bg:'#FAEEDA',fg:'#7A4A00'},'#D4537E':{bg:'#FBEAF0',fg:'#72243E'},'#E24B4A':{bg:'#FCEBEB',fg:'#7A1212'},'#0F6E56':{bg:'#E1F5EE',fg:'#04342C'},'#888780':{bg:'#F1EFE8',fg:'#2C2C2A'},'#639922':{bg:'#EAF3DE',fg:'#27500A'},'#2D6A4F':{bg:'#D8F3DC',fg:'#1B4332'}};
  return m[col]||{bg:'#D8F3DC',fg:'#1B4332'};
}
function bclass(c){return{doctor:'b-doc',specialist:'b-spec',service:'b-svc',lab:'b-lab',info:'b-info'}[c]||'b-info';}
function blabel(c){return{doctor:'Doctor',specialist:'Specialist',service:'Service',lab:'Lab/Diagnostic',info:'Clinic Info'}[c]||c;}
function hl(t,q){if(!q)return t||'';return (t||'').replace(new RegExp('('+q.replace(/[.*+?^${}()|[\]\\]/g,'\\$&')+')','gi'),'<mark>$1</mark>');}
function cp(t){navigator.clipboard.writeText(t||'').then(()=>toast('Copied!'));}
function toast(m){const t=document.getElementById('_toast');t.textContent=m;t.style.opacity='1';setTimeout(()=>{t.style.opacity='0';},2200);}
function today(){return new Date().toISOString().slice(0,10);}
function updateClock(){const n=new Date();document.getElementById('clock').textContent=n.toLocaleString('en-IN',{weekday:'short',day:'2-digit',month:'short',hour:'2-digit',minute:'2-digit'});}
function togglePwVis(id,btn){const el=document.getElementById(id);el.type=el.type==='password'?'text':'password';btn.textContent=el.type==='password'?'👁':'🙈';}

function updateStats(){
  document.getElementById('nb-dir').textContent=STORE.dir.length;
  document.getElementById('nb-staff').textContent=STORE.staff.length;
  document.getElementById('nb-sops').textContent=STORE.sops.length;
  document.getElementById('nb-vendors').textContent=STORE.vendors.length;
  document.getElementById('nb-docs').textContent=STORE.docs.length;
  document.getElementById('st-doc').textContent=STORE.dir.filter(d=>d.cat==='doctor').length;
  document.getElementById('st-staff').textContent=STORE.staff.length;
  document.getElementById('st-sop').textContent=STORE.sops.length;
  document.getElementById('st-vendor').textContent=STORE.vendors.length;
  document.getElementById('adm-docs').textContent=STORE.dir.filter(d=>d.cat==='doctor').length;
  document.getElementById('adm-staff').textContent=STORE.staff.length;
  document.getElementById('adm-sops').textContent=STORE.sops.length;
  document.getElementById('adm-vendors').textContent=STORE.vendors.length;
  document.getElementById('adm-docsf').textContent=STORE.docs.length;
  document.getElementById('adm-creds').textContent=STORE.creds.length;
}

// ═══════════════════════════════════════════
//  NAV
// ═══════════════════════════════════════════
let curPage='dashboard';
function goTab(page){
  document.querySelectorAll('.ntab').forEach(x=>x.classList.remove('active'));
  document.querySelectorAll('.page').forEach(x=>x.classList.remove('active'));
  const tab=document.querySelector(`.ntab[data-page="${page}"]`);
  if(tab)tab.classList.add('active');
  const pg=document.getElementById('page-'+page);
  if(pg)pg.classList.add('active');
  curPage=page;
  if(page==='staff')renderStaff();
  if(page==='directory')renderDir();
  if(page==='sops')renderSops();
  if(page==='vendors')renderVendors();
  if(page==='documents')renderDocs();
  if(page==='credentials'){document.getElementById('vault-lock-screen').style.display=vaultOpen?'none':'block';document.getElementById('vault-unlock-screen').classList.toggle('open',vaultOpen);if(vaultOpen)renderCreds();}
}
document.querySelectorAll('.ntab').forEach(b=>{
  b.addEventListener('click',()=>goTab(b.dataset.page));
});

// ═══════════════════════════════════════════
//  ADMIN MODE
// ═══════════════════════════════════════════
function toggleAdminMode(){
  adminMode=!adminMode;
  const btn=document.getElementById('admin-toggle-btn');
  const ibtn=document.getElementById('admin-mode-btn-inline');
  if(adminMode){
    btn.textContent='🔓 Admin: ON';btn.classList.add('on');
    if(ibtn)ibtn.textContent='🔒 Disable Admin Mode';
    toast('Admin Mode enabled — edit icons active');
  } else {
    btn.textContent='🔒 Admin Mode';btn.classList.remove('on');
    if(ibtn)ibtn.textContent='🔓 Enable Admin Mode';
    toast('Admin Mode disabled');
  }
  renderDir();renderStaff();renderSops();renderVendors();renderDocs();
}

// ═══════════════════════════════════════════
//  GLOBAL SEARCH
// ═══════════════════════════════════════════
function searchGlobal(q){
  goTab('search');
  document.getElementById('gsearch').value=q;
  runGlobalSearch(q);
}
function runGlobalSearch(q){
  const con=document.getElementById('global-search-results');
  if(!q.trim()){con.innerHTML='<div style="text-align:center;padding:40px 20px;color:var(--t3);font-size:13px;">Type to search across all sections — doctors, SOPs, vendors, staff, documents and credentials.</div>';return;}
  const qq=q.toLowerCase().trim();
  const groups=[];
  const drs=STORE.dir.filter(d=>[d.name,d.dept,d.sub,d.desc,...(d.tags||[])].join(' ').toLowerCase().includes(qq));
  if(drs.length)groups.push({label:'Doctors & Services',icon:'🩺',type:'Doctor',items:drs.map(d=>({name:d.name,sub:d.sub||d.dept,page:'directory'}))});
  const sps=STORE.staff.filter(s=>[s.name,s.role,s.dept,s.notes||''].join(' ').toLowerCase().includes(qq));
  if(sps.length)groups.push({label:'Staff',icon:'👥',type:'Staff',items:sps.map(s=>({name:s.name,sub:s.role+' · '+s.dept,page:'staff'}))});
  const sops=STORE.sops.filter(s=>[s.title,s.dept,s.desc,...(s.steps||[])].join(' ').toLowerCase().includes(qq));
  if(sops.length)groups.push({label:'SOPs',icon:'📄',type:'SOP',items:sops.map(s=>({name:s.title,sub:s.dept+' · '+s.version,page:'sops'}))});
  const vends=STORE.vendors.filter(v=>[v.name,v.cat,v.contact,v.phone,v.notes||''].join(' ').toLowerCase().includes(qq));
  if(vends.length)groups.push({label:'Vendors',icon:'📦',type:'Vendor',items:vends.map(v=>({name:v.name,sub:v.cat+' · '+v.contact,page:'vendors'}))});
  const docs=STORE.docs.filter(d=>[d.title,d.cat,d.owner,d.notes||''].join(' ').toLowerCase().includes(qq));
  if(docs.length)groups.push({label:'Documents',icon:'📁',type:'Document',items:docs.map(d=>({name:d.title,sub:d.cat+' · '+d.owner,page:'documents'}))});
  if(!groups.length){con.innerHTML=`<div class="empty"><div class="ei">🔍</div><h3>No results for "${q}"</h3><p>Try a different keyword or browse sections from the nav.</p></div>`;return;}
  con.innerHTML=`<div style="font-size:12px;color:var(--t3);margin-bottom:14px;">Found results across ${groups.length} section(s) for "<strong>${q}</strong>"</div>`+groups.map(g=>`
    <div class="sr-group">
      <div class="sr-group-title">${g.icon} ${g.label}</div>
      ${g.items.map(item=>`<div class="sr-item" onclick="goTab('${item.page}')">
        <div class="sr-item-ico">${g.icon}</div>
        <div class="sr-item-body">
          <div class="sr-item-name">${item.name}</div>
          <div class="sr-item-sub">${item.sub}</div>
        </div>
        <span class="sr-item-type">${g.type}</span>
      </div>`).join('')}
    </div>`).join('');
}
const gs=document.getElementById('gsearch'),gsc=document.getElementById('gsclear');
gs.addEventListener('input',()=>{gsc.style.display=gs.value?'block':'none';runGlobalSearch(gs.value);});
gsc.addEventListener('click',()=>{gs.value='';gsc.style.display='none';runGlobalSearch('');});
document.getElementById('msearch').addEventListener('input',function(){const q=this.value;document.getElementById('sclear').style.display=q?'block':'none';if(q.length>1)searchGlobal(q);});
document.getElementById('sclear').addEventListener('click',function(){document.getElementById('msearch').value='';this.style.display='none';});

// ═══════════════════════════════════════════
//  DIRECTORY (Doctors)
// ═══════════════════════════════════════════
let curCat='all',curDept='all',curDirQ='',expandId=null,editDirId=null;

function renderDir(){
  const q=curDirQ.toLowerCase().trim();
  let list=STORE.dir.filter(d=>{
    const cok=curCat==='all'||d.cat===curCat;
    const dok=curDept==='all'||d.dept.toLowerCase().includes(curDept.toLowerCase());
    const sok=!q||[d.name,d.dept,d.sub,d.desc,...(d.tags||[])].join(' ').toLowerCase().includes(q);
    return cok&&dok&&sok;
  });
  const s=document.getElementById('ssort').value;
  list.sort((a,b)=>s==='name'?a.name.localeCompare(b.name):s==='dept'?a.dept.localeCompare(b.dept):a.cat.localeCompare(b.cat));
  ['all','doctor','specialist','service','lab','info'].forEach(c=>{
    const n=c==='all'?STORE.dir.length:STORE.dir.filter(d=>d.cat===c).length;
    const el=document.getElementById('fcnt-'+c);if(el)el.textContent=n;
  });
  document.getElementById('nb-dir').textContent=STORE.dir.length;
  document.getElementById('rcnt').textContent=list.length?`${list.length} result${list.length!==1?'s':''} found`:'';
  const con=document.getElementById('rcon');
  if(!list.length){con.innerHTML=`<div class="empty"><div class="ei">🔍</div><h3>No results found</h3><p>Try a different search or clear filters.</p></div>`;return;}
  con.innerHTML=list.map(d=>{
    const av=getAvStyle(d.col||'#2D6A4F');
    const isExp=expandId===d.id;
    const hasCred=d.cred&&(d.cred.hisId||d.cred.pacs||d.cred.labCred||d.cred.other);
    const credHtml=hasCred?`<div class="cred-panel"><div class="det-h">🔒 System Credentials</div>${d.cred.hisId?`<div class="cred-row"><span class="cred-lbl">HIS Login</span><span class="cred-val">${d.cred.hisId}</span><button class="cred-copy" onclick="cp('${d.cred.hisId}')">Copy</button></div>`:''}${d.cred.pacs?`<div class="cred-row"><span class="cred-lbl">PACS</span><span class="cred-val">${d.cred.pacs}</span><button class="cred-copy" onclick="cp('${d.cred.pacs}')">Copy</button></div>`:''}${d.cred.labCred?`<div class="cred-row"><span class="cred-lbl">Lab System</span><span class="cred-val">${d.cred.labCred}</span><button class="cred-copy" onclick="cp('${d.cred.labCred}')">Copy</button></div>`:''}${d.cred.other?`<div class="cred-row"><span class="cred-lbl">Other</span><span class="cred-val">${d.cred.other}</span></div>`:''}</div>`:'';
    const tagsHtml=(d.tags||[]).map(t=>`<span class="tag">${t}</span>`).join('');
    return`<div class="card">
      <div class="av" style="background:${av.bg};color:${av.fg}">${d.ini||'?'}</div>
      <div class="cb">
        <div class="ctop">
          <span class="cname">${hl(d.name,q)}</span>
          <span class="badge ${bclass(d.cat)}">${blabel(d.cat)}</span>
          <span class="avail ${d.avail==='yes'?'av-y':'av-p'}"><span class="avail-dot"></span>${d.avail==='yes'?'Available':'Visiting/Scheduled'}</span>
          ${hasCred?'<span class="badge" style="background:#D8F3DC;color:#1B4332">🔒 Credentials</span>':''}
        </div>
        <div class="csub">${hl(d.sub||'',q)}</div>
        <div class="cdesc">${hl(d.desc||'',q)}</div>
        <div class="cmeta">
          <span class="mi">📞 ${d.phone||'—'}</span>
          ${d.timing?`<span class="mi">🕐 ${d.timing}</span>`:''}
          ${d.loc?`<span class="mi">📍 ${d.loc}</span>`:''}
        </div>
        <div class="cactions">
          <button class="bsm p" onclick="cp('${d.phone||''}')">📞 Copy</button>
          ${d.wa?`<button class="bsm" onclick="window.open('https://wa.me/91${d.wa}','_blank')">💬 WhatsApp</button>`:''}
          ${d.email?`<button class="bsm" onclick="cp('${d.email}')">📧 Email</button>`:''}
          <button class="bsm" onclick="toggleDirExp('${d.id}')">${isExp?'▲ Less':'▼ Details'}</button>
          ${adminMode?`<button class="bsm" onclick="openDirModal('${d.id}')">✎ Edit</button>`:''}
          ${d.url?`<button class="bsm" onclick="window.open('${d.url}','_blank')">🌐</button>`:''}
        </div>
        <div class="det ${isExp?'open':''}" id="det_${d.id}">
          <div class="det-grid">
            <div>
              <div class="det-h">Contact Details</div>
              <div class="det-row"><span class="det-lbl">Phone</span><span>${d.phone||'—'}</span></div>
              ${d.wa?`<div class="det-row"><span class="det-lbl">WhatsApp</span><span>${d.wa}</span></div>`:''}
              <div class="det-row"><span class="det-lbl">Email</span><span>${d.email||'—'}</span></div>
              <div class="det-row"><span class="det-lbl">Location</span><span>${d.loc||'—'}</span></div>
              <div class="det-row"><span class="det-lbl">Hours</span><span>${d.timing||'—'}</span></div>
            </div>
            <div>
              <div class="det-h">Tags</div>
              <div class="tag-list">${tagsHtml||'<span style="font-size:11px;color:var(--t3)">None</span>'}</div>
            </div>
          </div>
          ${credHtml}
        </div>
      </div>
    </div>`;
  }).join('');
}
function toggleDirExp(id){expandId=expandId===id?null:id;renderDir();}
function setDirQ(q){curDirQ=q;renderDir();}
function filterSop(dept){
  document.getElementById('sop-dept-filter').value=dept;
  renderSops();
}

// Dir Modal
let editDirId_=null;
function openDirModal(id){
  editDirId_=id||null;
  const d=id?STORE.dir.find(x=>x.id===id):null;
  document.getElementById('dir-modal-title').textContent=d?'Edit Entry':'Add Entry';
  document.getElementById('dir-del-btn').style.display=d?'inline-flex':'none';
  document.getElementById('d-cat').value=d?d.cat:'doctor';
  document.getElementById('d-avail').value=d?d.avail:'yes';
  document.getElementById('d-name').value=d?d.name:'';
  document.getElementById('d-dept').value=d?d.dept:'';
  document.getElementById('d-sub').value=d?d.sub:'';
  document.getElementById('d-desc').value=d?d.desc:'';
  document.getElementById('d-tags').value=d?(d.tags||[]).join(', '):'';
  document.getElementById('d-url').value=d?d.url||'':'';
  document.getElementById('d-phone').value=d?d.phone:'9505900500';
  document.getElementById('d-email').value=d?d.email:'info@jadeclinics.in';
  document.getElementById('d-wa').value=d?d.wa||'':'';
  document.getElementById('d-timing').value=d?d.timing:'';
  document.getElementById('d-loc').value=d?d.loc:'';
  const cr=d&&d.cred?d.cred:{};
  document.getElementById('d-his-id').value=cr.hisId||'';
  document.getElementById('d-his-pw').value=cr.hisPw||'';
  document.getElementById('d-pacs').value=cr.pacs||'';
  document.getElementById('d-lab-cred').value=cr.labCred||'';
  document.getElementById('d-other-cred').value=cr.other||'';
  document.querySelectorAll('.mtab').forEach(t=>t.classList.remove('active'));
  document.querySelectorAll('.mtab-pane').forEach(t=>t.classList.remove('active'));
  document.querySelector('.mtab[data-mtab="basic"]').classList.add('active');
  document.getElementById('mt-basic').classList.add('active');
  document.getElementById('dir-overlay').classList.add('open');
}
function closeDirModal(){document.getElementById('dir-overlay').classList.remove('open');}
function saveDirEntry(){
  const name=document.getElementById('d-name').value.trim();
  if(!name){toast('Please enter a name');return;}
  const cols={doctor:'#378ADD',specialist:'#7F77DD',service:'#1D9E75',lab:'#D85A30',info:'#2D6A4F'};
  const cat=document.getElementById('d-cat').value;
  const entry={
    id:editDirId_||uid(),cat,
    name,dept:document.getElementById('d-dept').value,
    sub:document.getElementById('d-sub').value,
    desc:document.getElementById('d-desc').value,
    tags:document.getElementById('d-tags').value.split(',').map(t=>t.trim()).filter(Boolean),
    url:document.getElementById('d-url').value,
    avail:document.getElementById('d-avail').value,
    phone:document.getElementById('d-phone').value,
    email:document.getElementById('d-email').value,
    wa:document.getElementById('d-wa').value,
    timing:document.getElementById('d-timing').value,
    loc:document.getElementById('d-loc').value,
    col:cols[cat]||'#2D6A4F',
    ini:name.split(' ').slice(0,2).map(w=>w[0]).join('').toUpperCase(),
    cred:{hisId:document.getElementById('d-his-id').value,hisPw:document.getElementById('d-his-pw').value,pacs:document.getElementById('d-pacs').value,labCred:document.getElementById('d-lab-cred').value,other:document.getElementById('d-other-cred').value}
  };
  if(editDirId_){const i=STORE.dir.findIndex(x=>x.id===editDirId_);if(i>=0)STORE.dir[i]=entry;else STORE.dir.unshift(entry);}
  else STORE.dir.unshift(entry);
  save();closeDirModal();renderDir();toast('Entry saved!');
}
function deleteEntry(){
  if(!editDirId_||!confirm('Delete this entry?'))return;
  STORE.dir=STORE.dir.filter(x=>x.id!==editDirId_);
  save();closeDirModal();renderDir();toast('Entry deleted');
}

// Dir filter tabs
document.querySelectorAll('.ftab').forEach(b=>{
  b.addEventListener('click',()=>{document.querySelectorAll('.ftab').forEach(x=>x.classList.remove('active'));b.classList.add('active');curCat=b.dataset.cat;renderDir();});
});
document.querySelectorAll('.si[data-dept]').forEach(i=>{
  i.addEventListener('click',()=>{document.querySelectorAll('.si[data-dept]').forEach(x=>x.classList.remove('active'));i.classList.add('active');curDept=i.dataset.dept;renderDir();});
});
document.getElementById('ssort').addEventListener('change',renderDir);

// Modal tabs
document.querySelectorAll('.mtab').forEach(b=>{
  b.addEventListener('click',()=>{
    document.querySelectorAll('.mtab').forEach(x=>x.classList.remove('active'));
    document.querySelectorAll('.mtab-pane').forEach(x=>x.classList.remove('active'));
    b.classList.add('active');
    document.getElementById('mt-'+b.dataset.mtab).classList.add('active');
  });
});

// ═══════════════════════════════════════════
//  STAFF
// ═══════════════════════════════════════════
let editStaffId=null;
const STAFF_COLORS=['#378ADD','#1D9E75','#D85A30','#D4537E','#EF9F27','#7F77DD','#E24B4A'];

function renderStaff(){
  const q=(document.getElementById('staff-search').value||'').toLowerCase();
  const dept=document.getElementById('staff-dept-filter').value;
  let list=STORE.staff.filter(s=>{
    const deptOk=dept==='all'||s.dept===dept;
    const qOk=!q||[s.name,s.role,s.dept,s.notes||''].join(' ').toLowerCase().includes(q);
    return deptOk&&qOk;
  });
  document.getElementById('nb-staff').textContent=STORE.staff.length;
  const g=document.getElementById('staff-grid');
  if(!list.length){g.innerHTML=`<div class="empty"><div class="ei">👥</div><h3>No staff found</h3><p>Add staff or try a different filter.</p></div>`;return;}
  const deptColors={Reception:'#378ADD',Nursing:'#D4537E',Lab:'#D85A30',Pharmacy:'#0F6E56',Radiology:'#7F77DD',Admin:'#2D6A4F',Housekeeping:'#888780',IT:'#EF9F27'};
  g.innerHTML=list.map(s=>{
    const col=deptColors[s.dept]||'#378ADD';
    const av=getAvStyle(col);
    const ini=s.name.split(' ').slice(0,2).map(w=>w[0]).join('').toUpperCase();
    return`<div class="staff-card">
      <div class="staff-top">
        <div class="staff-av" style="background:${av.bg};color:${av.fg}">${ini}</div>
        <div>
          <div class="staff-name">${s.name}</div>
          <div class="staff-role">${s.role}</div>
          <span class="badge b-staff" style="margin-top:2px">${s.dept}</span>
        </div>
      </div>
      <div class="staff-detail">
        <div class="staff-row">⏰ <span>${s.shift} shift</span></div>
        ${s.phone?`<div class="staff-row">📞 <a href="tel:${s.phone}" style="color:var(--jade)">${s.phone}</a></div>`:''}
        ${s.email?`<div class="staff-row">📧 <span>${s.email}</span></div>`:''}
        ${s.backup?`<div class="staff-row">👤 Backup: <span>${s.backup}</span></div>`:''}
        ${s.responsibilities?`<div class="staff-row" style="font-size:11px;color:var(--t3);margin-top:3px">${s.responsibilities.slice(0,80)}${s.responsibilities.length>80?'…':''}</div>`:''}
        ${s.login&&adminMode?`<div class="staff-row" style="margin-top:4px;">🔒 <span>Login: <code>${s.login}</code></span></div>`:''}
      </div>
      <div class="staff-actions">
        ${s.phone?`<button class="bsm p" onclick="cp('${s.phone}')">📞 Copy</button>`:''}
        ${adminMode?`<button class="bsm" onclick="openStaffModal('${s.id}')">✎ Edit</button>`:''}
      </div>
    </div>`;
  }).join('');
}

function openStaffModal(id){
  editStaffId=id||null;
  const s=id?STORE.staff.find(x=>x.id===id):null;
  document.getElementById('staff-modal-title').textContent=s?'Edit Staff':'Add Staff Member';
  document.getElementById('staff-del-btn').style.display=s?'inline-flex':'none';
  document.getElementById('s-name').value=s?s.name:'';
  document.getElementById('s-role').value=s?s.role:'';
  document.getElementById('s-dept').value=s?s.dept:'Reception';
  document.getElementById('s-shift').value=s?s.shift:'General';
  document.getElementById('s-phone').value=s?s.phone:'';
  document.getElementById('s-email').value=s?s.email:'';
  document.getElementById('s-backup').value=s?s.backup||'':'';
  document.getElementById('s-responsibilities').value=s?s.responsibilities||'':'';
  document.getElementById('s-notes').value=s?s.notes||'':'';
  document.getElementById('s-login').value=s?s.login||'':'';
  document.getElementById('s-pw').value=s?s.pw||'':'';
  document.getElementById('s-access').value=s?s.access||'':'';
  document.getElementById('staff-overlay').classList.add('open');
}
function closeStaffModal(){document.getElementById('staff-overlay').classList.remove('open');}
function saveStaff(){
  const name=document.getElementById('s-name').value.trim();
  if(!name){toast('Please enter a name');return;}
  const entry={id:editStaffId||uid(),name,role:document.getElementById('s-role').value,dept:document.getElementById('s-dept').value,shift:document.getElementById('s-shift').value,phone:document.getElementById('s-phone').value,email:document.getElementById('s-email').value,backup:document.getElementById('s-backup').value,responsibilities:document.getElementById('s-responsibilities').value,notes:document.getElementById('s-notes').value,login:document.getElementById('s-login').value,pw:document.getElementById('s-pw').value,access:document.getElementById('s-access').value};
  if(editStaffId){const i=STORE.staff.findIndex(x=>x.id===editStaffId);if(i>=0)STORE.staff[i]=entry;else STORE.staff.unshift(entry);}
  else STORE.staff.unshift(entry);
  save();closeStaffModal();renderStaff();toast('Staff saved!');
}
function deleteStaff(){
  if(!editStaffId||!confirm('Delete this staff record?'))return;
  STORE.staff=STORE.staff.filter(x=>x.id!==editStaffId);
  save();closeStaffModal();renderStaff();toast('Staff deleted');
}
document.getElementById('staff-search').addEventListener('input',renderStaff);
document.getElementById('staff-dept-filter').addEventListener('change',renderStaff);

// ═══════════════════════════════════════════
//  SOPs
// ═══════════════════════════════════════════
let editSopId=null;
let sopSteps=[];

function renderSops(){
  const q=(document.getElementById('sop-search').value||'').toLowerCase();
  const dept=document.getElementById('sop-dept-filter').value;
  let list=STORE.sops.filter(s=>{
    const dOk=dept==='all'||s.dept===dept;
    const qOk=!q||[s.title,s.dept,s.desc,...(s.steps||[])].join(' ').toLowerCase().includes(q);
    return dOk&&qOk;
  });
  document.getElementById('nb-sops').textContent=STORE.sops.length;
  const g=document.getElementById('sop-grid');
  if(!list.length){g.innerHTML=`<div class="empty"><div class="ei">📄</div><h3>No SOPs found</h3><p>Add your first SOP or change the filter.</p></div>`;return;}
  const deptColors={Front_Desk:'#378ADD',Billing:'#D4537E',Lab:'#D85A30',Radiology:'#7F77DD',Pharmacy:'#0F6E56',Nursing:'#1D9E75',Admin:'#2D6A4F'};
  g.innerHTML=list.map(s=>{
    const col=deptColors[s.dept]||'#2D6A4F';
    return`<div class="sop-card">
      <div class="sop-top">
        <span class="sop-title">📄 ${s.title}</span>
        <span class="sop-dept-tag">${s.dept}</span>
      </div>
      <div class="sop-desc">${s.desc||''}</div>
      <div class="sop-meta">
        <span>👤 ${s.owner}</span>
        <span class="ver-badge">⚙ ${s.version}</span>
        ${s.updated?`<span>🗓 ${s.updated}`:''}
        ${s.escalation?`<span>🔔 ${s.escalation}</span>`:''}
      </div>
      ${s.steps&&s.steps.length?`<div class="sop-steps">${s.steps.slice(0,4).map((step,i)=>`<div class="sop-step"><span class="sop-step-num">${i+1}</span><span>${step}</span></div>`).join('')}${s.steps.length>4?`<div style="font-size:10.5px;color:var(--t3);margin-top:4px;">+${s.steps.length-4} more steps</div>`:''}</div>`:''}
      <div class="sop-actions">
        <button class="bsm p" onclick="openSopModal('${s.id}')">📖 Open</button>
        ${adminMode?`<button class="bsm" onclick="openSopModal('${s.id}')">✎ Edit</button>`:''}
        <button class="bsm" onclick="cp(JSON.stringify(STORE.sops.find(x=>x.id==='${s.id}')))">📋 Copy</button>
      </div>
    </div>`;
  }).join('');
}

function openSopModal(id){
  editSopId=id||null;
  const s=id?STORE.sops.find(x=>x.id===id):null;
  document.getElementById('sop-modal-title').textContent=s?'Edit SOP':'Add SOP';
  document.getElementById('sop-del-btn').style.display=s?'inline-flex':'none';
  document.getElementById('sop-title').value=s?s.title:'';
  document.getElementById('sop-dept').value=s?s.dept:'Front Desk';
  document.getElementById('sop-owner').value=s?s.owner:'';
  document.getElementById('sop-version').value=s?s.version:'v1.0';
  document.getElementById('sop-desc').value=s?s.desc:'';
  document.getElementById('sop-escalation').value=s?s.escalation||'':'';
  sopSteps=s?[...(s.steps||[])]:[''];
  renderSopSteps();
  document.getElementById('sop-overlay').classList.add('open');
}
function closeSopModal(){document.getElementById('sop-overlay').classList.remove('open');}
function renderSopSteps(){
  const ed=document.getElementById('sop-steps-editor');
  ed.innerHTML=sopSteps.map((step,i)=>`<div class="sop-step-row">
    <span style="font-size:11px;font-weight:600;color:var(--jade-dark);min-width:20px">${i+1}.</span>
    <input type="text" class="fi" value="${step.replace(/"/g,'&quot;')}" oninput="sopSteps[${i}]=this.value" placeholder="Step ${i+1}...">
    <button class="btn" onclick="removeSopStep(${i})" style="padding:5px 9px;font-size:11px;">✕</button>
  </div>`).join('');
}
function addSopStep(){sopSteps.push('');renderSopSteps();}
function removeSopStep(i){sopSteps.splice(i,1);renderSopSteps();}
function saveSop(){
  const title=document.getElementById('sop-title').value.trim();
  if(!title){toast('Please enter an SOP title');return;}
  const entry={id:editSopId||uid(),title,dept:document.getElementById('sop-dept').value,owner:document.getElementById('sop-owner').value,version:document.getElementById('sop-version').value,desc:document.getElementById('sop-desc').value,escalation:document.getElementById('sop-escalation').value,steps:sopSteps.filter(s=>s.trim()),updated:today()};
  if(editSopId){const i=STORE.sops.findIndex(x=>x.id===editSopId);if(i>=0)STORE.sops[i]=entry;else STORE.sops.unshift(entry);}
  else STORE.sops.unshift(entry);
  save();closeSopModal();renderSops();toast('SOP saved!');
}
function deleteSop(){
  if(!editSopId||!confirm('Delete this SOP?'))return;
  STORE.sops=STORE.sops.filter(x=>x.id!==editSopId);
  save();closeSopModal();renderSops();toast('SOP deleted');
}
document.getElementById('sop-search').addEventListener('input',renderSops);
document.getElementById('sop-dept-filter').addEventListener('change',renderSops);

// ═══════════════════════════════════════════
//  VENDORS
// ═══════════════════════════════════════════
let editVendorId=null;

function renderVendors(){
  const q=(document.getElementById('vendor-search').value||'').toLowerCase();
  const cat=document.getElementById('vendor-cat-filter').value;
  let list=STORE.vendors.filter(v=>{
    const cOk=cat==='all'||v.cat===cat;
    const qOk=!q||[v.name,v.cat,v.contact,v.phone,v.notes||''].join(' ').toLowerCase().includes(q);
    return cOk&&qOk;
  });
  document.getElementById('nb-vendors').textContent=STORE.vendors.length;
  const g=document.getElementById('vendor-grid');
  if(!list.length){g.innerHTML=`<div class="empty"><div class="ei">📦</div><h3>No vendors found</h3><p>Add your first vendor or change the filter.</p></div>`;return;}
  const catColors={'Medical Vendor':'#E24B4A','Diagnostics Partner':'#D85A30','Pharmacy Supplier':'#0F6E56','IT Support':'#378ADD','Internet/Telecom':'#7F77DD','Biomedical':'#EF9F27','Housekeeping':'#888780','Printer/Office':'#1D9E75'};
  g.innerHTML=list.map(v=>{
    const col=catColors[v.cat]||'#2D6A4F';
    return`<div class="vendor-card">
      <div class="vendor-name">📦 ${v.name}</div>
      <span class="vendor-cat badge" style="background:${getAvStyle(col).bg};color:${getAvStyle(col).fg}">${v.cat}</span>
      <div class="vendor-detail">
        ${v.contact?`<div class="vendor-row">👤 ${v.contact}</div>`:''}
        ${v.phone?`<div class="vendor-row">📞 <a href="tel:${v.phone}" style="color:var(--jade)">${v.phone}</a>${v.phone2?' / '+v.phone2:''}</div>`:''}
        ${v.email?`<div class="vendor-row">📧 ${v.email}</div>`:''}
        ${v.hours?`<div class="vendor-row">🕐 ${v.hours}</div>`:''}
        ${v.sla?`<div class="vendor-row">⚡ SLA: ${v.sla}</div>`:''}
        ${v.notes?`<div style="font-size:11px;color:var(--t3);margin-top:4px">${v.notes}</div>`:''}
      </div>
      <div class="vendor-actions">
        ${v.phone?`<button class="bsm p" onclick="cp('${v.phone}')">📞 Call</button>`:''}
        ${v.phone?`<button class="bsm" onclick="window.open('https://wa.me/91${v.phone}','_blank')">💬 WhatsApp</button>`:''}
        <button class="bsm" onclick="cp('${v.phone||''} ${v.contact||''} ${v.email||''}')">📋 Copy Contact</button>
        ${adminMode?`<button class="bsm" onclick="openVendorModal('${v.id}')">✎ Edit</button>`:''}
      </div>
    </div>`;
  }).join('');
}

function openVendorModal(id){
  editVendorId=id||null;
  const v=id?STORE.vendors.find(x=>x.id===id):null;
  document.getElementById('vendor-modal-title').textContent=v?'Edit Vendor':'Add Vendor';
  document.getElementById('vendor-del-btn').style.display=v?'inline-flex':'none';
  document.getElementById('v-name').value=v?v.name:'';
  document.getElementById('v-cat').value=v?v.cat:'Medical Vendor';
  document.getElementById('v-contact').value=v?v.contact||'':'';
  document.getElementById('v-phone').value=v?v.phone||'':'';
  document.getElementById('v-phone2').value=v?v.phone2||'':'';
  document.getElementById('v-email').value=v?v.email||'':'';
  document.getElementById('v-hours').value=v?v.hours||'':'';
  document.getElementById('v-sla').value=v?v.sla||'':'';
  document.getElementById('v-notes').value=v?v.notes||'':'';
  document.getElementById('vendor-overlay').classList.add('open');
}
function closeVendorModal(){document.getElementById('vendor-overlay').classList.remove('open');}
function saveVendor(){
  const name=document.getElementById('v-name').value.trim();
  if(!name){toast('Please enter a vendor name');return;}
  const entry={id:editVendorId||uid(),name,cat:document.getElementById('v-cat').value,contact:document.getElementById('v-contact').value,phone:document.getElementById('v-phone').value,phone2:document.getElementById('v-phone2').value,email:document.getElementById('v-email').value,hours:document.getElementById('v-hours').value,sla:document.getElementById('v-sla').value,notes:document.getElementById('v-notes').value,updated:today()};
  if(editVendorId){const i=STORE.vendors.findIndex(x=>x.id===editVendorId);if(i>=0)STORE.vendors[i]=entry;else STORE.vendors.unshift(entry);}
  else STORE.vendors.unshift(entry);
  save();closeVendorModal();renderVendors();toast('Vendor saved!');
}
function deleteVendor(){
  if(!editVendorId||!confirm('Delete this vendor?'))return;
  STORE.vendors=STORE.vendors.filter(x=>x.id!==editVendorId);
  save();closeVendorModal();renderVendors();toast('Vendor deleted');
}
document.getElementById('vendor-search').addEventListener('input',renderVendors);
document.getElementById('vendor-cat-filter').addEventListener('change',renderVendors);

// ═══════════════════════════════════════════
//  DOCUMENTS
// ═══════════════════════════════════════════
let editDocId=null;
const DOC_ICONS={HR_Policies:'📋','Clinical Forms':'🏥','Consent Forms':'✍️','Audit Files':'🔍','Vendor Contracts':'🤝','Government Licenses':'🏛','Training Manuals':'📚'};

function renderDocs(){
  const q=(document.getElementById('doc-search').value||'').toLowerCase();
  const cat=document.getElementById('doc-cat-filter').value;
  let list=STORE.docs.filter(d=>{
    const cOk=cat==='all'||d.cat===cat;
    const qOk=!q||[d.title,d.cat,d.owner,d.notes||''].join(' ').toLowerCase().includes(q);
    return cOk&&qOk;
  });
  document.getElementById('nb-docs').textContent=STORE.docs.length;
  const g=document.getElementById('doc-grid');
  if(!list.length){g.innerHTML=`<div class="empty"><div class="ei">📁</div><h3>No documents found</h3><p>Add your first document or change the filter.</p></div>`;return;}
  g.innerHTML=list.map(d=>{
    const ico=DOC_ICONS[d.cat]||'📄';
    return`<div class="doc-card">
      <div class="doc-ico">${ico}</div>
      <div class="doc-title">${d.title}</div>
      <span class="doc-cat">${d.cat}</span>
      <div class="doc-meta">
        ${d.version?`v${d.version} · `:''}${d.owner?`By ${d.owner}`:''}
        ${d.updated?`<br>Updated: ${d.updated}`:''}
        ${d.notes?`<br>${d.notes.slice(0,70)}${d.notes.length>70?'…':''}`:''}
      </div>
      <div class="doc-actions">
        ${d.url?`<button class="bsm p" onclick="window.open('${d.url}','_blank')">📎 Open</button>`:''}
        ${d.url?`<button class="bsm" onclick="cp('${d.url}')">🔗 Copy Link</button>`:''}
        ${adminMode?`<button class="bsm" onclick="openDocModal('${d.id}')">✎ Edit</button>`:''}
      </div>
    </div>`;
  }).join('');
}

function openDocModal(id){
  editDocId=id||null;
  const d=id?STORE.docs.find(x=>x.id===id):null;
  document.getElementById('doc-modal-title').textContent=d?'Edit Document':'Add Document';
  document.getElementById('doc-del-btn').style.display=d?'inline-flex':'none';
  document.getElementById('doc-title').value=d?d.title:'';
  document.getElementById('doc-cat').value=d?d.cat:'HR Policies';
  document.getElementById('doc-version').value=d?d.version||'':'';
  document.getElementById('doc-owner').value=d?d.owner||'':'';
  document.getElementById('doc-url').value=d?d.url||'':'';
  document.getElementById('doc-notes').value=d?d.notes||'':'';
  document.getElementById('doc-overlay').classList.add('open');
}
function closeDocModal(){document.getElementById('doc-overlay').classList.remove('open');}
function saveDoc(){
  const title=document.getElementById('doc-title').value.trim();
  if(!title){toast('Please enter a document title');return;}
  const entry={id:editDocId||uid(),title,cat:document.getElementById('doc-cat').value,version:document.getElementById('doc-version').value,owner:document.getElementById('doc-owner').value,url:document.getElementById('doc-url').value,notes:document.getElementById('doc-notes').value,updated:today()};
  if(editDocId){const i=STORE.docs.findIndex(x=>x.id===editDocId);if(i>=0)STORE.docs[i]=entry;else STORE.docs.unshift(entry);}
  else STORE.docs.unshift(entry);
  save();closeDocModal();renderDocs();toast('Document saved!');
}
function deleteDoc(){
  if(!editDocId||!confirm('Delete this document?'))return;
  STORE.docs=STORE.docs.filter(x=>x.id!==editDocId);
  save();closeDocModal();renderDocs();toast('Document deleted');
}
document.getElementById('doc-search').addEventListener('input',renderDocs);
document.getElementById('doc-cat-filter').addEventListener('change',renderDocs);

// ═══════════════════════════════════════════
//  CREDENTIAL VAULT
// ═══════════════════════════════════════════
let editCredId=null;

function pinInput(i){
  const val=document.getElementById('pin-'+i).value;
  if(val&&i<3)document.getElementById('pin-'+(i+1)).focus();
}
function pinKey(e,i){
  if(e.key==='Backspace'&&!document.getElementById('pin-'+i).value&&i>0)document.getElementById('pin-'+(i-1)).focus();
  if(e.key==='Enter')checkPin();
}
function checkPin(){
  const pin=[0,1,2,3].map(i=>document.getElementById('pin-'+i).value).join('');
  if(pin===ADMIN_PIN){
    vaultOpen=true;
    document.getElementById('vault-lock-screen').style.display='none';
    document.getElementById('vault-unlock-screen').classList.add('open');
    document.getElementById('pin-error').style.display='none';
    renderCreds();
  } else {
    document.getElementById('pin-error').style.display='block';
    [0,1,2,3].forEach(i=>{document.getElementById('pin-'+i).value='';});
    document.getElementById('pin-0').focus();
  }
}
function lockVault(){
  vaultOpen=false;
  document.getElementById('vault-lock-screen').style.display='block';
  document.getElementById('vault-unlock-screen').classList.remove('open');
  [0,1,2,3].forEach(i=>{document.getElementById('pin-'+i).value='';});
}

function renderCreds(){
  const g=document.getElementById('cred-vault-grid');
  if(!STORE.creds.length){g.innerHTML=`<div class="empty"><div class="ei">🔒</div><h3>No credentials stored</h3><p>Add system logins and passwords.</p></div>`;return;}
  g.innerHTML=STORE.creds.map(c=>`<div class="cred-vault-card">
    <div class="cred-system-name">🔑 ${c.system}</div>
    <span class="cred-system-type">${c.type}</span>
    <div class="cred-field">
      <div class="cred-field-label">Username</div>
      <div class="cred-field-value">
        <span class="cred-field-text">${c.user||'—'}</span>
        <button class="cred-copy-btn" onclick="cp('${c.user||''}')">Copy</button>
      </div>
    </div>
    <div class="cred-field">
      <div class="cred-field-label">Password</div>
      <div class="cred-field-value">
        <span class="cred-field-text" id="pw-${c.id}" style="filter:blur(4px)">${c.pass||'(not set)'}</span>
        <button class="cred-eye" onclick="toggleCredPw('${c.id}')">👁</button>
        <button class="cred-copy-btn" onclick="cp('${c.pass||''}')">Copy</button>
      </div>
    </div>
    ${c.owner?`<div class="cred-updated">👤 Owner: ${c.owner}</div>`:''}
    ${c.notes?`<div class="cred-updated">📝 ${c.notes}</div>`:''}
    ${c.updated?`<div class="cred-updated">🗓 Updated: ${c.updated}</div>`:''}
    <div style="display:flex;gap:5px;margin-top:10px;">
      ${adminMode?`<button class="bsm" onclick="openCredModal('${c.id}')">✎ Edit</button>`:''}
    </div>
  </div>`).join('');
}

function toggleCredPw(id){
  const el=document.getElementById('pw-'+id);
  el.style.filter=el.style.filter?'':'blur(4px)';
}

function openCredModal(id){
  if(!vaultOpen){toast('Please unlock the vault first');return;}
  editCredId=id||null;
  const c=id?STORE.creds.find(x=>x.id===id):null;
  document.getElementById('cred-modal-title').textContent=c?'Edit Credential':'Add Credential';
  document.getElementById('cred-del-btn').style.display=c?'inline-flex':'none';
  document.getElementById('cr-system').value=c?c.system:'';
  document.getElementById('cr-type').value=c?c.type:'HIS Login';
  document.getElementById('cr-user').value=c?c.user||'':'';
  document.getElementById('cr-pass').value=c?c.pass||'':'';
  document.getElementById('cr-owner').value=c?c.owner||'':'';
  document.getElementById('cr-notes').value=c?c.notes||'':'';
  document.getElementById('cred-overlay').classList.add('open');
}
function closeCredModal(){document.getElementById('cred-overlay').classList.remove('open');}
function saveCred(){
  const system=document.getElementById('cr-system').value.trim();
  if(!system){toast('Please enter a system name');return;}
  const entry={id:editCredId||uid(),system,type:document.getElementById('cr-type').value,user:document.getElementById('cr-user').value,pass:document.getElementById('cr-pass').value,owner:document.getElementById('cr-owner').value,notes:document.getElementById('cr-notes').value,updated:today()};
  if(editCredId){const i=STORE.creds.findIndex(x=>x.id===editCredId);if(i>=0)STORE.creds[i]=entry;else STORE.creds.unshift(entry);}
  else STORE.creds.unshift(entry);
  save();closeCredModal();renderCreds();toast('Credential saved!');
}
function deleteCred(){
  if(!editCredId||!confirm('Delete this credential?'))return;
  STORE.creds=STORE.creds.filter(x=>x.id!==editCredId);
  save();closeCredModal();renderCreds();toast('Credential deleted');
}

// ═══════════════════════════════════════════
//  ADMIN / DATA MANAGEMENT
// ═══════════════════════════════════════════
function changePIN(){
  const pin=document.getElementById('new-pin-input').value.trim();
  if(!/^\d{4}$/.test(pin)){toast('PIN must be exactly 4 digits');return;}
  ADMIN_PIN=pin;save();toast('PIN updated successfully!');
  document.getElementById('new-pin-input').value='';
}
function exportData(){
  const data=JSON.stringify({dir:STORE.dir,staff:STORE.staff,sops:STORE.sops,vendors:STORE.vendors,docs:STORE.docs,creds:STORE.creds},null,2);
  const a=document.createElement('a');
  a.href='data:application/json;charset=utf-8,'+encodeURIComponent(data);
  a.download='jade-clinics-data-'+today()+'.json';a.click();
  toast('Data exported!');
}
function importData(e){
  const file=e.target.files[0];if(!file)return;
  const reader=new FileReader();
  reader.onload=ev=>{
    try{
      const d=JSON.parse(ev.target.result);
      if(d.dir)STORE.dir=d.dir;if(d.staff)STORE.staff=d.staff;
      if(d.sops)STORE.sops=d.sops;if(d.vendors)STORE.vendors=d.vendors;
      if(d.docs)STORE.docs=d.docs;if(d.creds)STORE.creds=d.creds;
      save();updateStats();toast('Data imported successfully!');
    }catch(err){toast('Invalid JSON file');}
  };reader.readAsText(file);
}
function resetData(){
  STORE.dir=getDefaultDir();STORE.staff=getDefaultStaff();
  STORE.sops=getDefaultSops();STORE.vendors=getDefaultVendors();
  STORE.docs=getDefaultDocs();STORE.creds=getDefaultCreds();
  save();updateStats();toast('Data reset to defaults');
}

// ═══════════════════════════════════════════
//  FAB MENU
// ═══════════════════════════════════════════
let fabOpen=false;
function toggleFabMenu(){fabOpen=!fabOpen;document.getElementById('fab-menu').classList.toggle('open',fabOpen);}
function closeFabMenu(){fabOpen=false;document.getElementById('fab-menu').classList.remove('open');}
document.addEventListener('click',e=>{if(!e.target.closest('#fab-btn')&&!e.target.closest('#fab-menu'))closeFabMenu();});

// ═══════════════════════════════════════════
//  OVERLAYS — close on backdrop click
// ═══════════════════════════════════════════
['dir-overlay','staff-overlay','sop-overlay','vendor-overlay','doc-overlay','cred-overlay'].forEach(id=>{
  document.getElementById(id).addEventListener('click',e=>{if(e.target===e.currentTarget)document.getElementById(id).classList.remove('open');});
});

// ═══════════════════════════════════════════
//  INIT
// ═══════════════════════════════════════════
updateClock();setInterval(updateClock,30000);
updateStats();
renderDir();
</script>
</body>
</html>

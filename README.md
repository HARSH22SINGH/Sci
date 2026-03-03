# Sci
Sci
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
<meta name="theme-color" content="#1c3557">
<title>NeuroPath — SCI Rehabilitation Platform v2</title>
<link href="https://fonts.googleapis.com/css2?family=Sora:wght@300;400;500;600;700;800&family=Lora:ital,wght@0,400;0,600;1,400&family=IBM+Plex+Mono:wght@400;500;600&display=swap" rel="stylesheet">
<script src="https://cdnjs.cloudflare.com/ajax/libs/sql.js/1.10.2/sql-wasm.js"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/Chart.js/4.4.0/chart.umd.min.js"></script>
<style>
*,*::before,*::after{margin:0;padding:0;box-sizing:border-box;-webkit-tap-highlight-color:transparent;}
:root{
  --navy:#1c3557;--blue:#2563eb;--blue-s:#dbeafe;--teal:#0d9488;--teal-s:#ccfbf1;
  --green:#16a34a;--green-s:#dcfce7;--amber:#d97706;--amber-s:#fef3c7;
  --red:#dc2626;--red-s:#fee2e2;--purple:#7c3aed;--purple-s:#ede9fe;
  --bg:#f0f4ff;--card:#fff;--text:#1a2332;--muted:#64748b;--border:#e2e8f0;
  --adm-bg:#0d1117;--adm-surf:#161b22;--adm-card:#1c2330;--adm-border:#30363d;
  --adm-border2:#21262d;--adm-text:#e6edf3;--adm-muted:#7d8590;
  --adm-blue:#2f81f7;--adm-green:#3fb950;--adm-warn:#d29922;--adm-red:#f85149;--adm-teal:#39c5cf;
}
html,body{height:100%;font-family:'Sora',sans-serif;background:#0d1117;}
body{overflow:hidden;position:fixed;width:100%;}

/* ═══════════ SPLASH ═══════════ */
#splash{
position:fixed;inset:0;z-index:9999;
background:linear-gradient(160deg,#0a1628 0%,#1c3557 45%,#0d3a6e 100%);
display:flex;flex-direction:column;align-items:center;justify-content:center;
padding:32px 24px;transition:opacity .5s,transform .5s;overflow-y:auto;
}
#splash.hide{opacity:0;transform:scale(1.04);pointer-events:none;}
.sp-logo{width:84px;height:84px;border-radius:26px;background:linear-gradient(135deg,#2563eb,#0d9488);display:flex;align-items:center;justify-content:center;font-size:40px;margin-bottom:18px;box-shadow:0 10px 40px rgba(37,99,235,0.4);animation:logoFloat 3s ease-in-out infinite;}
@keyframes logoFloat{0%,100%{transform:translateY(0);}50%{transform:translateY(-8px);}}
.sp-brand{font-family:'Lora',serif;font-size:38px;color:#fff;font-weight:600;letter-spacing:-1px;margin-bottom:3px;}
.sp-tag{font-size:12px;color:rgba(255,255,255,0.4);letter-spacing:1.5px;text-transform:uppercase;margin-bottom:40px;}

.role-tabs{display:flex;background:rgba(255,255,255,0.06);border-radius:14px;padding:4px;margin-bottom:22px;width:100%;max-width:340px;border:1px solid rgba(255,255,255,0.08);}
.role-tab{flex:1;padding:10px;border-radius:10px;font-size:13px;font-weight:700;cursor:pointer;color:rgba(255,255,255,0.4);transition:all .2s;text-align:center;border:none;background:none;font-family:'Sora',sans-serif;}
.role-tab.active{background:linear-gradient(135deg,#2563eb,#1d4ed8);color:#fff;box-shadow:0 4px 14px rgba(37,99,235,0.35);}

.login-card{background:rgba(255,255,255,0.05);border:1px solid rgba(255,255,255,0.1);border-radius:24px;padding:26px 22px;width:100%;max-width:340px;backdrop-filter:blur(20px);}
.login-title{font-size:17px;font-weight:700;color:#fff;margin-bottom:5px;}
.login-sub{font-size:12px;color:rgba(255,255,255,0.45);margin-bottom:20px;line-height:1.5;}
.lf-label{display:block;font-size:11px;font-weight:700;color:rgba(255,255,255,0.45);text-transform:uppercase;letter-spacing:0.5px;margin-bottom:5px;}
.lf-input{width:100%;padding:12px 14px;background:rgba(255,255,255,0.07);border:1.5px solid rgba(255,255,255,0.1);border-radius:12px;color:#fff;font-size:14px;font-family:'Sora',sans-serif;transition:border-color .15s;margin-bottom:13px;}
.lf-input:focus{outline:none;border-color:rgba(37,99,235,0.7);background:rgba(37,99,235,0.1);}
.lf-input::placeholder{color:rgba(255,255,255,0.25);}
.lf-btn{width:100%;padding:14px;background:linear-gradient(135deg,#2563eb,#1d4ed8);border:none;border-radius:13px;color:#fff;font-size:15px;font-weight:700;cursor:pointer;font-family:'Sora',sans-serif;box-shadow:0 6px 20px rgba(37,99,235,0.35);transition:all .2s;display:flex;align-items:center;justify-content:center;gap:8px;}
.lf-btn:hover{transform:translateY(-1px);box-shadow:0 10px 28px rgba(37,99,235,0.5);}
.lf-btn:active{transform:scale(0.97);}
.lf-btn.adm-btn{background:linear-gradient(135deg,#2f81f7,#1a5fb4);}
.lf-err{background:rgba(220,38,38,0.15);border:1px solid rgba(220,38,38,0.3);color:#fca5a5;font-size:12px;padding:10px 12px;border-radius:10px;margin-bottom:12px;display:none;}
.lf-hint{font-size:11px;color:rgba(255,255,255,0.2);text-align:center;margin-top:13px;line-height:1.6;}
.cred-box{background:rgba(255,255,255,0.04);border:1px dashed rgba(255,255,255,0.12);border-radius:10px;padding:10px 12px;margin-top:14px;}
.cred-box-title{font-size:10px;color:rgba(255,255,255,0.3);font-weight:700;text-transform:uppercase;letter-spacing:0.5px;margin-bottom:6px;}
.cred-row{font-size:11px;color:rgba(255,255,255,0.4);font-family:'IBM Plex Mono',monospace;margin-bottom:3px;}

/* ═══════════ PATIENT APP ═══════════ */
#pat-app{height:100%;display:none;flex-direction:column;overflow:hidden;background:var(--bg);}
.pat-topbar{background:var(--navy);padding:14px 18px;display:flex;align-items:center;justify-content:space-between;flex-shrink:0;box-shadow:0 2px 16px rgba(0,0,0,0.2);}
.pat-tb-left{display:flex;align-items:center;gap:9px;}
.pat-tb-logo{width:30px;height:30px;border-radius:9px;background:linear-gradient(135deg,#2563eb,#0d9488);display:flex;align-items:center;justify-content:center;font-size:15px;}
.pat-tb-brand{font-family:'Lora',serif;font-size:17px;color:#fff;font-weight:600;}
.pat-tb-right{display:flex;align-items:center;gap:8px;}
.tb-btn{width:33px;height:33px;border-radius:9px;background:rgba(255,255,255,0.08);border:none;cursor:pointer;display:flex;align-items:center;justify-content:center;position:relative;}
.tb-btn svg{width:15px;height:15px;stroke:rgba(255,255,255,0.7);fill:none;stroke-width:2;}
.tb-ndot{position:absolute;top:6px;right:6px;width:7px;height:7px;background:#f87171;border-radius:50%;border:1.5px solid var(--navy);}
.tb-ava{width:33px;height:33px;border-radius:9px;display:flex;align-items:center;justify-content:center;font-size:12px;font-weight:800;color:#fff;cursor:pointer;}

.p-screens{flex:1;overflow:hidden;position:relative;}
.p-screen{position:absolute;inset:0;overflow-y:auto;overflow-x:hidden;display:none;flex-direction:column;-webkit-overflow-scrolling:touch;}
.p-screen::-webkit-scrollbar{width:0;}
.p-screen.active{display:flex;animation:scIn .2s ease;}
@keyframes scIn{from{opacity:0;transform:translateY(6px);}to{opacity:1;transform:translateY(0);}}

.p-nav{background:var(--card);border-top:1px solid var(--border);display:flex;padding:8px 0 14px;flex-shrink:0;box-shadow:0 -4px 20px rgba(28,53,87,0.07);}
.p-nav-btn{flex:1;display:flex;flex-direction:column;align-items:center;gap:3px;cursor:pointer;padding:4px 2px;border:none;background:none;font-family:'Sora',sans-serif;transition:all .15s;position:relative;}
.p-nav-ico{width:36px;height:36px;border-radius:10px;display:flex;align-items:center;justify-content:center;}
.p-nav-ico svg{width:18px;height:18px;stroke:var(--muted);fill:none;stroke-width:1.8;}
.p-nav-lbl{font-size:9px;color:var(--muted);font-weight:600;}
.p-nav-btn.active .p-nav-ico{background:var(--navy);}
.p-nav-btn.active .p-nav-ico svg{stroke:#fff;}
.p-nav-btn.active .p-nav-lbl{color:var(--navy);font-weight:700;}
.p-nav-badge{position:absolute;top:1px;right:calc(50% - 22px);min-width:14px;height:14px;background:var(--red);border-radius:7px;font-size:8px;font-weight:800;color:#fff;display:flex;align-items:center;justify-content:center;padding:0 3px;}

.hero{background:linear-gradient(135deg,var(--navy) 0%,#1e4a7a 60%,#0d3a6e 100%);padding:18px 18px 24px;position:relative;overflow:hidden;flex-shrink:0;}
.hero::before{content:'';position:absolute;top:-60px;right:-40px;width:220px;height:220px;border-radius:50%;background:rgba(37,99,235,0.13);}
.hero::after{content:'';position:absolute;bottom:-40px;left:40px;width:140px;height:140px;border-radius:50%;background:rgba(13,148,136,0.1);}
.hero-z{position:relative;z-index:1;}
.h-eye{font-size:11px;color:rgba(255,255,255,0.5);font-weight:600;letter-spacing:0.5px;text-transform:uppercase;margin-bottom:3px;}
.h-title{font-size:23px;font-weight:800;color:#fff;letter-spacing:-0.5px;margin-bottom:3px;}
.h-sub{font-size:12px;color:rgba(255,255,255,0.6);}
.h-badge{display:inline-flex;align-items:center;gap:5px;margin-top:10px;background:rgba(255,255,255,0.1);border:1px solid rgba(255,255,255,0.15);padding:5px 12px;border-radius:20px;}
.h-bdot{width:5px;height:5px;background:#4ade80;border-radius:50%;animation:bdotPulse 2s infinite;}
@keyframes bdotPulse{0%,100%{opacity:1;}50%{opacity:.4;}}
.h-btxt{font-size:11px;color:rgba(255,255,255,0.85);font-weight:600;}

.sb{flex:1;overflow-y:auto;padding:14px 16px;-webkit-overflow-scrolling:touch;}
.sb::-webkit-scrollbar{width:0;}
.sec{font-size:11px;font-weight:700;text-transform:uppercase;letter-spacing:1px;color:var(--muted);display:flex;justify-content:space-between;align-items:center;margin:0 0 9px;}
.sec-a{font-size:11px;font-weight:700;color:var(--blue);cursor:pointer;}
.card{background:var(--card);border-radius:19px;padding:15px;margin-bottom:13px;border:1px solid var(--border);box-shadow:0 2px 10px rgba(28,53,87,0.07);}
.card-t{font-size:13px;font-weight:700;color:var(--text);margin-bottom:11px;}
.prog-row{margin-bottom:11px;}
.prog-lr{display:flex;justify-content:space-between;margin-bottom:5px;}
.prog-n{font-size:12px;font-weight:600;color:var(--text);}
.prog-p{font-size:12px;font-weight:800;}
.prog-track{height:8px;background:#e2e8f0;border-radius:4px;overflow:hidden;}
.prog-fill{height:100%;border-radius:4px;transition:width 1s ease;}

.hgrid{display:grid;grid-template-columns:1fr 1fr;gap:9px;margin-bottom:13px;}
.hcard{background:var(--card);border-radius:17px;padding:12px;border:1px solid var(--border);box-shadow:0 1px 6px rgba(28,53,87,0.05);display:flex;align-items:center;gap:9px;}
.hico{width:36px;height:36px;border-radius:11px;display:flex;align-items:center;justify-content:center;font-size:16px;flex-shrink:0;}
.hval{font-size:17px;font-weight:800;color:var(--text);line-height:1;letter-spacing:-0.5px;}
.hunit{font-size:10px;font-weight:500;color:var(--muted);}
.hlbl{font-size:10px;color:var(--muted);font-weight:500;margin-top:1px;}
.htrend{font-size:10px;font-weight:700;margin-top:2px;}

.qagrid{display:grid;grid-template-columns:repeat(4,1fr);gap:8px;margin-bottom:13px;}
.qaitem{background:var(--card);border-radius:15px;padding:11px 5px;border:1px solid var(--border);display:flex;flex-direction:column;align-items:center;gap:5px;cursor:pointer;transition:all .15s;box-shadow:0 1px 5px rgba(28,53,87,0.05);}
.qaitem:active{transform:scale(0.93);}
.qaico{width:34px;height:34px;border-radius:10px;display:flex;align-items:center;justify-content:center;font-size:16px;}
.qalbl{font-size:9px;font-weight:700;color:var(--muted);text-align:center;}

.pain-scale{display:flex;gap:5px;margin-top:8px;}
.pb{flex:1;height:33px;border-radius:9px;border:2px solid transparent;cursor:pointer;font-size:12px;font-weight:700;transition:all .15s;font-family:'Sora',sans-serif;}
.pb.sel{border-color:var(--navy);transform:scale(1.08);box-shadow:0 3px 10px rgba(28,53,87,0.2);}
.mood-row{display:flex;gap:7px;margin-top:8px;}
.mbtn{flex:1;height:42px;border-radius:11px;border:2px solid transparent;cursor:pointer;font-size:20px;display:flex;align-items:center;justify-content:center;transition:all .15s;background:var(--bg);}
.mbtn.sel{border-color:var(--blue);background:var(--blue-s);transform:scale(1.1);}

.wgrid{display:flex;gap:5px;flex-wrap:wrap;margin-top:8px;}
.wg{width:32px;height:40px;border-radius:8px;cursor:pointer;transition:all .15s;display:flex;align-items:center;justify-content:center;font-size:16px;border:1.5px solid var(--border);}
.wg.filled{background:linear-gradient(180deg,#bfdbfe,#3b82f6);border-color:#2563eb;box-shadow:0 2px 8px rgba(37,99,235,0.3);}

.meditem{display:flex;align-items:center;gap:10px;padding:10px 0;border-bottom:1px solid var(--border);}
.meditem:last-child{border-bottom:none;}
.medico{width:32px;height:32px;border-radius:9px;display:flex;align-items:center;justify-content:center;font-size:14px;flex-shrink:0;}
.medname{font-size:12px;font-weight:700;color:var(--text);}
.meddose{font-size:10px;color:var(--muted);}
.medchip{margin-left:auto;font-size:10px;font-weight:700;padding:3px 9px;border-radius:7px;white-space:nowrap;cursor:pointer;border:none;font-family:'Sora',sans-serif;}

.nitem{display:flex;gap:9px;padding:10px 0;border-bottom:1px solid var(--border);}
.nitem:last-child{border-bottom:none;}
.ndot{width:8px;height:8px;border-radius:50%;margin-top:4px;flex-shrink:0;}
.ntxt{font-size:12px;color:var(--text);line-height:1.5;flex:1;}
.ntime{font-size:10px;color:var(--muted);white-space:nowrap;}

.emgbtn{background:var(--red-s);border:2px solid #fca5a5;border-radius:19px;padding:15px;display:flex;align-items:center;gap:12px;cursor:pointer;transition:all .15s;margin-bottom:13px;}
.emgbtn:active{transform:scale(0.97);}
.emgico{width:44px;height:44px;background:var(--red);border-radius:13px;display:flex;align-items:center;justify-content:center;flex-shrink:0;box-shadow:0 4px 14px rgba(220,38,38,0.35);}
.emgico svg{width:21px;height:21px;stroke:#fff;fill:none;stroke-width:2;}

.lvl-tabs{display:flex;gap:0;overflow-x:auto;padding:9px 16px 0;background:var(--navy);flex-shrink:0;}
.lvl-tabs::-webkit-scrollbar{height:0;}
.ltab{padding:8px 14px;border-radius:9px 9px 0 0;font-size:12px;font-weight:700;cursor:pointer;color:rgba(255,255,255,0.4);white-space:nowrap;transition:all .15s;border:none;background:transparent;font-family:'Sora',sans-serif;}
.ltab.active{background:var(--bg);color:var(--navy);}
.lcnt{display:inline-block;width:18px;height:18px;border-radius:50%;font-size:10px;font-weight:800;text-align:center;line-height:18px;margin-left:4px;}
.ex-scroll{flex:1;overflow-y:auto;padding:13px 15px;-webkit-overflow-scrolling:touch;}
.ex-scroll::-webkit-scrollbar{width:0;}

.vcard{background:var(--card);border-radius:20px;overflow:hidden;margin-bottom:14px;border:1.5px solid var(--border);box-shadow:0 2px 10px rgba(28,53,87,0.07);cursor:pointer;transition:all .2s;}
.vcard:active{transform:scale(0.97);}
.vcard.done{border-color:#86efac;background:#f0fdf4;}
.vthumb{position:relative;height:145px;overflow:hidden;background:linear-gradient(135deg,#1c3557,#1e4a7a);}
.vthumb-img{width:100%;height:100%;object-fit:cover;opacity:0.65;}
.vplay-wrap{position:absolute;inset:0;display:flex;align-items:center;justify-content:center;}
.play-circle{width:50px;height:50px;border-radius:50%;background:rgba(255,255,255,0.92);display:flex;align-items:center;justify-content:center;box-shadow:0 4px 18px rgba(0,0,0,0.3);}
.play-tri{width:0;height:0;border-top:9px solid transparent;border-bottom:9px solid transparent;border-left:17px solid var(--blue);margin-left:4px;}
.vcat-badge{position:absolute;top:9px;left:9px;background:rgba(0,0,0,0.55);color:#fff;font-size:10px;font-weight:700;padding:3px 8px;border-radius:6px;text-transform:uppercase;backdrop-filter:blur(4px);}
.vdur-badge{position:absolute;bottom:9px;right:9px;background:rgba(0,0,0,0.65);color:#fff;font-size:10px;font-weight:600;padding:2px 7px;border-radius:5px;font-family:'IBM Plex Mono',monospace;}
.vdone-badge{position:absolute;top:9px;right:9px;background:#16a34a;color:#fff;font-size:10px;font-weight:800;padding:3px 8px;border-radius:6px;}
.vinfo{padding:12px 14px 13px;}
.vname{font-size:14px;font-weight:800;color:var(--text);margin-bottom:3px;}
.vmeta{font-size:11px;color:var(--muted);margin-bottom:8px;}
.vrow{display:flex;gap:6px;align-items:center;}
.etag{font-size:10px;font-weight:700;padding:3px 8px;border-radius:6px;text-transform:uppercase;letter-spacing:0.2px;}
.vsbtn{margin-left:auto;padding:7px 14px;border-radius:10px;border:none;font-size:12px;font-weight:700;cursor:pointer;font-family:'Sora',sans-serif;color:#fff;transition:all .15s;}
.vsbtn:active{transform:scale(0.95);}
.vprog{height:3px;background:#e2e8f0;border-radius:2px;margin-top:9px;overflow:hidden;}
.vprog-fill{height:100%;border-radius:2px;transition:width .6s;}

.chat-wrap{display:flex;flex-direction:column;gap:11px;padding:4px 0 14px;}
.chat-row{display:flex;gap:8px;align-items:flex-end;}
.chat-row.me{flex-direction:row-reverse;}
.chat-ava{width:27px;height:27px;border-radius:9px;flex-shrink:0;display:flex;align-items:center;justify-content:center;font-size:13px;}
.bubble{max-width:82%;padding:11px 14px;border-radius:17px;font-size:13px;line-height:1.55;font-weight:500;}
.bubble.ai{background:var(--card);border:1px solid var(--border);color:var(--text);border-bottom-left-radius:5px;}
.bubble.me{background:var(--navy);color:#fff;border-bottom-right-radius:5px;}
.t-bub{display:flex;gap:5px;padding:11px 14px;background:var(--card);border:1px solid var(--border);border-radius:17px;border-bottom-left-radius:5px;width:fit-content;}
.tdot{width:7px;height:7px;border-radius:50%;background:var(--muted);animation:tdota .8s ease-in-out infinite;}
.tdot:nth-child(2){animation-delay:.15s;}
.tdot:nth-child(3){animation-delay:.3s;}
@keyframes tdota{0%,60%,100%{transform:translateY(0);opacity:.4;}30%{transform:translateY(-5px);opacity:1;}}
.chat-bar{display:flex;gap:9px;padding:12px 15px;background:var(--card);border-top:1px solid var(--border);flex-shrink:0;}
.chat-inp{flex:1;padding:11px 13px;border:1.5px solid var(--border);border-radius:13px;font-size:13px;font-family:'Sora',sans-serif;color:var(--text);background:var(--bg);resize:none;max-height:80px;}
.chat-inp:focus{outline:none;border-color:var(--blue);}
.chat-send{width:42px;height:42px;background:var(--blue);border-radius:12px;border:none;cursor:pointer;display:flex;align-items:center;justify-content:center;box-shadow:0 4px 12px rgba(37,99,235,0.3);}
.chat-send svg{width:15px;height:15px;stroke:#fff;fill:none;stroke-width:2.5;}
.ai-sug{display:inline-flex;padding:7px 12px;background:var(--blue-s);border:1px solid #93c5fd;border-radius:10px;font-size:11px;font-weight:600;color:var(--blue);cursor:pointer;margin:4px;transition:all .15s;}
.ai-sug:active{transform:scale(0.94);}

.msitem{display:flex;align-items:center;gap:10px;padding:10px 0;border-bottom:1px solid var(--border);}
.msitem:last-child{border-bottom:none;}
.mschk{width:25px;height:25px;border-radius:50%;display:flex;align-items:center;justify-content:center;flex-shrink:0;font-size:11px;font-weight:700;}
.ms-done{background:var(--green);color:#fff;}
.ms-todo{background:var(--border);color:var(--muted);}
.msname{font-size:12px;font-weight:600;color:var(--text);}
.mswk{font-size:10px;color:var(--muted);}

.streak-grid{display:flex;gap:5px;justify-content:space-between;margin-top:8px;}
.sday{flex:1;display:flex;flex-direction:column;align-items:center;gap:4px;}
.scircle{width:30px;height:30px;border-radius:50%;display:flex;align-items:center;justify-content:center;font-size:11px;font-weight:700;}
.slbl{font-size:9px;color:var(--muted);font-weight:600;}

.acard{background:var(--card);border-radius:17px;padding:14px;margin-bottom:11px;display:flex;gap:12px;align-items:center;border:1px solid var(--border);box-shadow:0 1px 6px rgba(28,53,87,0.05);}
.adate{border-radius:13px;overflow:hidden;flex-shrink:0;text-align:center;width:48px;}
.amonth{background:var(--blue);color:#fff;font-size:9px;font-weight:800;padding:4px;text-transform:uppercase;}
.aday{background:var(--blue-s);color:var(--navy);font-size:21px;font-weight:800;padding:4px 0;font-family:'Lora',serif;}
.aname{font-size:13px;font-weight:700;color:var(--text);}
.asub{font-size:11px;color:var(--muted);margin-top:2px;}
.amode{margin-left:auto;font-size:10px;font-weight:700;padding:3px 8px;border-radius:7px;white-space:nowrap;}
.ctitem{display:flex;align-items:center;gap:10px;padding:10px 0;border-bottom:1px solid var(--border);}
.ctitem:last-child{border-bottom:none;}
.ctava{width:38px;height:38px;border-radius:11px;color:#fff;font-size:14px;font-weight:800;display:flex;align-items:center;justify-content:center;flex-shrink:0;}
.ctname{font-size:13px;font-weight:700;color:var(--text);}
.ctrole{font-size:11px;color:var(--muted);}
.ctcall{padding:6px 13px;background:var(--blue-s);border:none;border-radius:9px;color:var(--blue);font-size:11px;font-weight:700;cursor:pointer;font-family:'Sora',sans-serif;}

.prof-hero{background:linear-gradient(135deg,var(--navy),#1e4a7a);padding:26px 18px 30px;text-align:center;}
.profava{width:76px;height:76px;border-radius:21px;display:flex;align-items:center;justify-content:center;font-size:26px;font-weight:800;color:#fff;margin:0 auto 11px;box-shadow:0 8px 24px rgba(0,0,0,0.3);}
.profname{font-size:21px;font-weight:800;color:#fff;letter-spacing:-0.3px;}
.profsub{font-size:12px;color:rgba(255,255,255,0.55);margin-top:3px;}
.stitem{display:flex;align-items:center;gap:12px;padding:12px 0;border-bottom:1px solid var(--border);cursor:pointer;}
.stitem:last-child{border-bottom:none;}
.stico{width:36px;height:36px;border-radius:10px;display:flex;align-items:center;justify-content:center;font-size:16px;flex-shrink:0;}
.stname{font-size:13px;font-weight:600;color:var(--text);}
.stsub{font-size:11px;color:var(--muted);}
.starrow{margin-left:auto;color:var(--muted);font-size:18px;}
.logout-btn{width:100%;padding:13px;background:var(--red-s);border:1.5px solid #fca5a5;border-radius:13px;color:var(--red);font-size:14px;font-weight:700;cursor:pointer;font-family:'Sora',sans-serif;margin-top:8px;transition:all .15s;}

/* Change Password Form */
.pw-form{background:var(--bg);border-radius:13px;padding:14px;margin-bottom:13px;border:1px solid var(--border);}
.pw-form input{width:100%;padding:10px 12px;border:1.5px solid var(--border);border-radius:10px;font-size:13px;font-family:'Sora',sans-serif;color:var(--text);background:var(--card);margin-bottom:9px;}
.pw-form input:focus{outline:none;border-color:var(--blue);}
.pw-form button{width:100%;padding:11px;background:var(--blue);border:none;border-radius:10px;color:#fff;font-size:13px;font-weight:700;cursor:pointer;font-family:'Sora',sans-serif;}

/* Video modal */
.vmodal-bg{position:fixed;inset:0;background:rgba(0,0,0,0.65);z-index:200;display:none;align-items:flex-end;backdrop-filter:blur(5px);}
.vmodal-bg.open{display:flex;}
.vmodal{background:var(--card);border-radius:26px 26px 0 0;width:100%;max-height:92vh;overflow-y:auto;animation:mUp .3s cubic-bezier(.4,0,.2,1);padding-bottom:20px;}
@keyframes mUp{from{transform:translateY(100%);}to{transform:translateY(0);}}
.vmplayer{background:#0d1117;height:205px;position:relative;display:flex;align-items:center;justify-content:center;border-radius:26px 26px 0 0;overflow:hidden;}
.vmplayer-bg{position:absolute;inset:0;background:linear-gradient(135deg,#0f2027,#203a43,#2c5364);}
.vmpov{position:absolute;inset:0;display:flex;flex-direction:column;align-items:center;justify-content:center;gap:9px;}
.vmpplay{width:62px;height:62px;border-radius:50%;background:rgba(37,99,235,0.88);display:flex;align-items:center;justify-content:center;cursor:pointer;box-shadow:0 6px 22px rgba(37,99,235,0.45);transition:transform .15s;}
.vmpplay:active{transform:scale(0.92);}
.vmptitle{color:#fff;font-size:14px;font-weight:700;text-align:center;padding:0 18px;}
.vmpsub{color:rgba(255,255,255,0.45);font-size:12px;}
.timer-view{display:none;flex-direction:column;align-items:center;justify-content:center;gap:12px;position:absolute;inset:0;}
.tnum{font-family:'IBM Plex Mono',monospace;font-size:50px;font-weight:700;color:#fff;letter-spacing:3px;}
.tbtns{display:flex;gap:10px;}
.tbtn{width:42px;height:42px;border-radius:11px;background:rgba(255,255,255,0.12);border:none;cursor:pointer;color:#fff;font-size:17px;display:flex;align-items:center;justify-content:center;transition:all .15s;}
.tbtn:active{background:rgba(255,255,255,0.22);}
.vmbody{padding:16px 16px 0;}
.vmtitle{font-size:17px;font-weight:800;color:var(--text);margin-bottom:5px;}
.vmtags{display:flex;gap:6px;flex-wrap:wrap;margin-bottom:13px;}
.reps-box{display:flex;align-items:center;gap:12px;background:var(--blue-s);border-radius:13px;padding:11px 15px;margin-bottom:13px;}
.repsnum{font-size:25px;font-weight:800;color:var(--blue);}
.repsadj{display:flex;gap:8px;margin-left:auto;}
.repbtn{width:33px;height:33px;border-radius:9px;border:none;cursor:pointer;font-size:18px;font-weight:700;}
.vm-instr{font-size:12px;color:var(--muted);line-height:1.7;margin-bottom:15px;background:var(--bg);border-radius:11px;padding:12px;}
.vm-actions{display:flex;gap:9px;margin-bottom:13px;}
.vm-done{flex:1;padding:13px;background:var(--green);border:none;border-radius:13px;color:#fff;font-size:14px;font-weight:700;cursor:pointer;font-family:'Sora',sans-serif;box-shadow:0 4px 14px rgba(22,163,74,0.3);}
.vm-skip{padding:13px 16px;background:var(--bg);border:1.5px solid var(--border);border-radius:13px;color:var(--muted);font-size:13px;font-weight:700;cursor:pointer;font-family:'Sora',sans-serif;}
.drag-h{width:38px;height:4px;background:var(--border);border-radius:2px;margin:9px auto 0;cursor:pointer;}

/* ═══════════ ADMIN APP ═══════════ */
#adm-app{height:100%;display:none;background:var(--adm-bg);flex-direction:column;overflow:hidden;}
.adm-topbar{background:var(--adm-surf);border-bottom:1px solid var(--adm-border);height:50px;display:flex;align-items:center;padding:0 18px;gap:14px;flex-shrink:0;}
.adm-tb-brand{font-family:'Lora',serif;font-size:17px;color:var(--adm-text);font-weight:600;display:flex;align-items:center;gap:8px;}
.adm-tb-dot{width:8px;height:8px;border-radius:50%;background:linear-gradient(135deg,#2f81f7,#3fb950);box-shadow:0 0 8px rgba(47,129,247,0.6);}
.adm-tb-right{margin-left:auto;display:flex;align-items:center;gap:10px;}
.adm-status{display:flex;align-items:center;gap:5px;font-size:11px;font-family:'IBM Plex Mono',monospace;color:var(--adm-green);}
.adm-sdot{width:6px;height:6px;border-radius:50%;background:var(--adm-green);animation:sdotPulse 2s infinite;}
@keyframes sdotPulse{0%,100%{box-shadow:0 0 0 0 rgba(63,185,80,0.4);}50%{box-shadow:0 0 0 4px rgba(63,185,80,0);}}
.adm-tb-logout{padding:5px 12px;background:rgba(248,81,73,0.12);border:1px solid rgba(248,81,73,0.25);border-radius:7px;color:var(--adm-red);font-size:11px;font-weight:700;cursor:pointer;font-family:'Sora',sans-serif;}

.adm-body{display:flex;flex:1;overflow:hidden;}
.adm-sidebar{width:210px;background:var(--adm-surf);border-right:1px solid var(--adm-border);display:flex;flex-direction:column;overflow-y:auto;padding:12px 0 16px;flex-shrink:0;}
.adm-sidebar::-webkit-scrollbar{width:0;}
.adm-snav-sec{font-size:10px;font-weight:700;letter-spacing:1.2px;text-transform:uppercase;color:var(--adm-muted);padding:14px 14px 5px;}
.adm-snav-item{display:flex;align-items:center;gap:8px;padding:7px 14px;cursor:pointer;font-size:12px;font-weight:500;color:var(--adm-muted);transition:all .12s;border-left:2px solid transparent;margin:1px 0;}
.adm-snav-item:hover{color:var(--adm-text);background:rgba(255,255,255,0.03);}
.adm-snav-item.active{color:var(--adm-blue);background:rgba(47,129,247,0.08);border-left-color:var(--adm-blue);}
.adm-snav-item svg{width:13px;height:13px;stroke:currentColor;fill:none;stroke-width:2;flex-shrink:0;}
.adm-snav-badge{margin-left:auto;font-size:10px;font-weight:700;padding:2px 6px;border-radius:20px;}
.ab-blue{background:rgba(47,129,247,0.15);color:var(--adm-blue);}
.ab-green{background:rgba(63,185,80,0.15);color:var(--adm-green);}
.ab-red{background:rgba(248,81,73,0.15);color:var(--adm-red);}

.adm-main{flex:1;overflow-y:auto;background:var(--adm-bg);}
.adm-main::-webkit-scrollbar{width:6px;}
.adm-main::-webkit-scrollbar-thumb{background:var(--adm-border);border-radius:3px;}
.adm-sec{display:none;padding:20px;}
.adm-sec.active{display:block;}
.adm-ph{display:flex;justify-content:space-between;align-items:flex-start;margin-bottom:20px;}
.adm-pt{font-size:19px;font-weight:700;color:var(--adm-text);letter-spacing:-0.3px;}
.adm-ps{font-size:11px;color:var(--adm-muted);margin-top:2px;font-family:'IBM Plex Mono',monospace;}
.adm-acts{display:flex;gap:7px;}
.abtn{display:inline-flex;align-items:center;gap:5px;padding:7px 14px;border-radius:6px;font-size:11px;font-weight:600;cursor:pointer;border:none;font-family:'Sora',sans-serif;transition:all .15s;}
.abtn svg{width:11px;height:11px;stroke:currentColor;fill:none;stroke-width:2.5;}
.abtn-primary{background:var(--adm-blue);color:#fff;}
.abtn-primary:hover{background:#388bfd;}
.abtn-ghost{background:var(--adm-card);color:var(--adm-text);border:1px solid var(--adm-border);}
.abtn-ghost:hover{border-color:var(--adm-blue);color:var(--adm-blue);}
.abtn-danger{background:rgba(248,81,73,0.12);color:var(--adm-red);border:1px solid rgba(248,81,73,0.25);}
.abtn-danger:hover{background:var(--adm-red);color:#fff;}
.abtn-sm{padding:4px 9px;font-size:10px;}
.adm-sgrid{display:grid;grid-template-columns:repeat(4,1fr);gap:12px;margin-bottom:18px;}
.astat{background:var(--adm-card);border:1px solid var(--adm-border);border-radius:10px;padding:16px;position:relative;overflow:hidden;}
.astat::after{content:'';position:absolute;top:0;right:0;width:3px;height:100%;border-radius:0 10px 10px 0;}
.astat.sc-blue::after{background:var(--adm-blue);}
.astat.sc-green::after{background:var(--adm-green);}
.astat.sc-yellow::after{background:var(--adm-warn);}
.astat.sc-red::after{background:var(--adm-red);}
.astat-l{font-size:10px;color:var(--adm-muted);font-weight:500;text-transform:uppercase;letter-spacing:0.5px;margin-bottom:7px;}
.astat-v{font-size:26px;font-weight:800;color:var(--adm-text);line-height:1;letter-spacing:-1px;}
.astat-t{font-size:10px;margin-top:5px;font-family:'IBM Plex Mono',monospace;color:var(--adm-green);}
.adm-card{background:var(--adm-card);border:1px solid var(--adm-border);border-radius:10px;overflow:hidden;margin-bottom:14px;}
.adm-ch{padding:12px 16px;border-bottom:1px solid var(--adm-border2);display:flex;align-items:center;justify-content:space-between;}
.adm-ct{font-size:12px;font-weight:600;color:var(--adm-text);}
.adm-cm{font-size:11px;color:var(--adm-muted);font-family:'IBM Plex Mono',monospace;}
.adm-cb{padding:16px;}
.adm-g2{display:grid;grid-template-columns:1fr 1fr;gap:14px;margin-bottom:14px;}
.adm-g65{display:grid;grid-template-columns:1.5fr 1fr;gap:14px;margin-bottom:14px;}
.adm-tw{overflow-x:auto;}
table.adm-t{width:100%;border-collapse:collapse;}
table.adm-t th{text-align:left;font-size:10px;font-weight:700;letter-spacing:0.8px;text-transform:uppercase;color:var(--adm-muted);padding:9px 14px;background:var(--adm-surf);border-bottom:1px solid var(--adm-border);}
table.adm-t td{padding:11px 14px;font-size:11px;color:var(--adm-muted);border-bottom:1px solid var(--adm-border2);vertical-align:middle;}
table.adm-t tr:last-child td{border-bottom:none;}
table.adm-t tr:hover td{background:rgba(255,255,255,0.02);}
.tdprimary{font-size:12px;font-weight:600;color:var(--adm-text);}
.tdmono{font-family:'IBM Plex Mono',monospace;font-size:10px;}
.atag{display:inline-flex;align-items:center;padding:2px 7px;border-radius:4px;font-size:9px;font-weight:700;letter-spacing:0.3px;text-transform:uppercase;}
.at-blue{background:rgba(47,129,247,0.1);color:#58a6ff;border:1px solid rgba(47,129,247,0.2);}
.at-green{background:rgba(63,185,80,0.1);color:#3fb950;border:1px solid rgba(63,185,80,0.2);}
.at-yellow{background:rgba(210,153,34,0.1);color:#d29922;border:1px solid rgba(210,153,34,0.2);}
.at-red{background:rgba(248,81,73,0.1);color:#f85149;border:1px solid rgba(248,81,73,0.2);}
.at-gray{background:rgba(125,133,144,0.1);color:#7d8590;border:1px solid rgba(125,133,144,0.2);}
.at-teal{background:rgba(57,197,207,0.1);color:var(--adm-teal);border:1px solid rgba(57,197,207,0.2);}
.apbar{height:4px;background:var(--adm-border);border-radius:2px;overflow:hidden;}
.apbar-fill{height:100%;border-radius:2px;transition:width .8s;}
.aform-sec{background:var(--adm-card);border:1px solid var(--adm-border);border-radius:10px;padding:18px;margin-bottom:14px;}
.aform-title{font-size:11px;font-weight:700;text-transform:uppercase;letter-spacing:0.8px;color:var(--adm-muted);margin-bottom:14px;padding-bottom:10px;border-bottom:1px solid var(--adm-border2);}
.aform-row{display:grid;grid-template-columns:1fr 1fr;gap:12px;}
.afg{margin-bottom:12px;}
.alabel{display:block;font-size:10px;font-weight:700;color:var(--adm-muted);margin-bottom:4px;text-transform:uppercase;letter-spacing:0.5px;}
.ainput{width:100%;padding:7px 11px;background:var(--adm-surf);border:1px solid var(--adm-border);border-radius:6px;color:var(--adm-text);font-size:12px;font-family:'Sora',sans-serif;transition:border-color .15s;}
.ainput:focus{outline:none;border-color:var(--adm-blue);box-shadow:0 0 0 3px rgba(47,129,247,0.1);}
.ainput::placeholder{color:var(--adm-muted);}
select.ainput{cursor:pointer;}
textarea.ainput{resize:vertical;min-height:70px;}
.alog-item{display:flex;align-items:flex-start;gap:9px;padding:8px 0;border-bottom:1px solid var(--adm-border2);font-size:11px;}
.alog-item:last-child{border-bottom:none;}
.alog-dot{width:6px;height:6px;border-radius:50%;margin-top:3px;flex-shrink:0;}
.alog-time{font-family:'IBM Plex Mono',monospace;font-size:10px;color:var(--adm-muted);min-width:65px;flex-shrink:0;}
.alog-msg{color:var(--adm-muted);flex:1;line-height:1.4;}
.alog-msg strong{color:var(--adm-text);}
.amodal-bg{position:fixed;inset:0;background:rgba(0,0,0,0.65);z-index:500;display:none;align-items:center;justify-content:center;backdrop-filter:blur(5px);}
.amodal-bg.open{display:flex;}
.amodal{background:var(--adm-surf);border:1px solid var(--adm-border);border-radius:12px;width:540px;max-width:95vw;max-height:88vh;overflow-y:auto;box-shadow:0 20px 60px rgba(0,0,0,0.5);}
.amodal-h{padding:16px 18px;border-bottom:1px solid var(--adm-border);display:flex;justify-content:space-between;align-items:center;}
.amodal-t{font-size:14px;font-weight:700;color:var(--adm-text);}
.amodal-x{width:26px;height:26px;border-radius:6px;background:var(--adm-card);border:1px solid var(--adm-border);cursor:pointer;color:var(--adm-muted);font-size:15px;display:flex;align-items:center;justify-content:center;}
.amodal-b{padding:18px;}
.amodal-f{padding:12px 18px;border-top:1px solid var(--adm-border);display:flex;justify-content:flex-end;gap:8px;}

/* Admin Medications Panel */
.med-admin-item{display:flex;align-items:center;gap:10px;padding:10px 0;border-bottom:1px solid var(--adm-border2);}
.med-admin-item:last-child{border-bottom:none;}

/* Toast */
.toast-wrap{position:fixed;top:60px;left:50%;transform:translateX(-50%);z-index:9000;display:flex;flex-direction:column;gap:7px;width:calc(100% - 28px);max-width:380px;pointer-events:none;}
.toast{background:rgba(28,53,87,0.95);border-radius:13px;padding:11px 15px;display:flex;align-items:center;gap:9px;font-size:12px;color:#fff;box-shadow:0 8px 24px rgba(0,0,0,0.35);backdrop-filter:blur(10px);border-left:3px solid;animation:tIn .25s ease;pointer-events:all;}
.toast.success{border-left-color:#3fb950;}
.toast.error{border-left-color:#f85149;}
.toast.info{border-left-color:#2f81f7;}
.toast.warn{border-left-color:#d29922;}
@keyframes tIn{from{transform:translateY(-14px);opacity:0;}to{transform:translateY(0);opacity:1;}}
.fb{display:flex;justify-content:space-between;align-items:center;}

/* Messaging */
.msg-item{background:var(--card);border-radius:13px;padding:12px 14px;margin-bottom:9px;border:1px solid var(--border);cursor:pointer;}
.msg-unread{border-left:3px solid var(--blue);}
.msg-from{font-size:13px;font-weight:700;color:var(--text);}
.msg-preview{font-size:11px;color:var(--muted);margin-top:3px;}
.msg-time{font-size:10px;color:var(--muted);}

/* Patient Messages in Admin */
.msg-thread{background:var(--adm-card);border:1px solid var(--adm-border);border-radius:10px;padding:16px;margin-bottom:12px;}
.msg-thread-name{font-size:13px;font-weight:700;color:var(--adm-text);margin-bottom:5px;}
.msg-thread-msg{font-size:12px;color:var(--adm-muted);line-height:1.5;}
.msg-reply-area{width:100%;padding:8px 11px;background:var(--adm-surf);border:1px solid var(--adm-border);border-radius:6px;color:var(--adm-text);font-size:12px;font-family:'Sora',sans-serif;margin-top:9px;resize:none;min-height:60px;}
</style>
</head>
<body>

<!-- ══ SPLASH / LOGIN ══ -->
<div id="splash">
  <div class="sp-logo">🧠</div>
  <div class="sp-brand">NeuroPath</div>
  <div class="sp-tag">SCI Rehabilitation Platform v2</div>

  <div class="role-tabs">
    <button class="role-tab active" onclick="setRole('patient',this)">👤 Patient</button>
    <button class="role-tab" onclick="setRole('admin',this)">🔧 Admin / Clinician</button>
  </div>

  <div class="login-card">
    <div class="login-title" id="lc-title">Patient Sign In</div>
    <div class="login-sub" id="lc-sub">Access your personalised SCI rehabilitation program.</div>
    <div class="lf-err" id="lf-err">Incorrect credentials. Please try again.</div>
    <label class="lf-label">Email Address</label>
    <input class="lf-input" id="lf-email" type="email" placeholder="your@email.com" autocomplete="email">
    <label class="lf-label">Password</label>
    <input class="lf-input" id="lf-pass" type="password" placeholder="••••••••" autocomplete="current-password">
    <button class="lf-btn" id="lf-btn" onclick="doLogin()">
      <svg width="17" height="17" viewBox="0 0 24 24" fill="none" stroke="white" stroke-width="2.5"><path d="M15 3h4a2 2 0 012 2v14a2 2 0 01-2 2h-4M10 17l5-5-5-5M15 12H3"/></svg>
      Sign In
    </button>
    <div class="lf-hint" id="lc-hint">Your data is encrypted & HIPAA compliant 🔒</div>
    <div class="cred-box" id="demo-creds">
      <div class="cred-box-title">Demo Credentials</div>
      <div class="cred-row">james@neuropath.com · rehab1000</div>
      <div class="cred-row">maria@neuropath.com · rehab2000</div>
    </div>
  </div>
</div>

<!-- ══ PATIENT APP ══ -->
<div id="pat-app">
  <div class="pat-topbar">
    <div class="pat-tb-left">
      <div class="pat-tb-logo">🧠</div>
      <div class="pat-tb-brand">NeuroPath</div>
    </div>
    <div class="pat-tb-right">
      <button class="tb-btn" onclick="patGoTo('notifs')">
        <svg viewBox="0 0 24 24"><path d="M18 8A6 6 0 006 8c0 7-3 9-3 9h18s-3-2-3-9M13.73 21a2 2 0 01-3.46 0"/></svg>
        <span class="tb-ndot" id="notif-dot" style="display:none;"></span>
      </button>
      <button class="tb-btn" onclick="patGoTo('messages')">
        <svg viewBox="0 0 24 24"><path d="M21 15a2 2 0 01-2 2H7l-4 4V5a2 2 0 012-2h14a2 2 0 012 2z"/></svg>
        <span class="tb-ndot" id="msg-dot" style="display:none;"></span>
      </button>
      <div class="tb-ava" id="pat-ava" style="background:#2563eb;" onclick="patGoTo('profile')">JM</div>
    </div>
  </div>
  
  <div class="p-screens">
    <!-- HOME -->
    <div class="p-screen active" id="ps-home">
      <div class="hero">
        <div class="hero-z">
          <div class="fb">
            <div>
              <div class="h-eye" id="h-greet">Good Morning ☀️</div>
              <div class="h-title" id="h-name">—</div>
              <div class="h-sub" id="h-sub">—</div>
              <div class="h-badge"><span class="h-bdot"></span><span class="h-btxt" id="h-status">Active Rehabilitation</span></div>
            </div>
            <div style="text-align:center;cursor:pointer;" onclick="patGoTo('goals')">
              <svg style="transform:rotate(-90deg);display:block;" width="70" height="70" viewBox="0 0 70 70">
                <circle style="fill:none;stroke:rgba(255,255,255,0.15);stroke-width:7;" cx="35" cy="35" r="28"/>
                <circle id="h-ring" style="fill:none;stroke-linecap:round;stroke-width:7;transition:stroke-dashoffset 1.2s;stroke:#4ade80;" cx="35" cy="35" r="28" stroke-dasharray="176" stroke-dashoffset="57"/>
              </svg>
              <div style="font-size:10px;color:rgba(255,255,255,0.45);margin-top:-3px;" id="h-ring-pct">68%</div>
            </div>
          </div>
        </div>
      </div>
      <div class="sb">
        <div class="sec">Quick Actions</div>
        <div class="qagrid">
          <div class="qaitem" onclick="patGoTo('exercises')"><div class="qaico" style="background:var(--blue-s);">💪</div><span class="qalbl">Exercises</span></div>
          <div class="qaitem" onclick="patGoTo('ai')"><div class="qaico" style="background:#ede9fe;">🧠</div><span class="qalbl">Ask AI</span></div>
          <div class="qaitem" onclick="patGoTo('messages')"><div class="qaico" style="background:var(--teal-s);">💬</div><span class="qalbl">Messages</span></div>
          <div class="qaitem" onclick="patGoTo('appointments')"><div class="qaico" style="background:var(--amber-s);">📅</div><span class="qalbl">Schedule</span></div>
        </div>
        <div class="sec">Today's Health <span class="sec-a" onclick="toast('Syncing health data…','info')">Sync ↻</span></div>
        <div class="hgrid">
          <div class="hcard"><div class="hico" style="background:#fee2e2;">❤️</div><div><div class="hval">72 <span class="hunit">bpm</span></div><div class="hlbl">Heart Rate</div><div class="htrend" style="color:var(--green);">↓ Normal</div></div></div>
          <div class="hcard"><div class="hico" style="background:var(--blue-s);">💧</div><div><div class="hval">98 <span class="hunit">%</span></div><div class="hlbl">SpO₂</div><div class="htrend" style="color:var(--green);">↑ Excellent</div></div></div>
          <div class="hcard"><div class="hico" style="background:var(--green-s);">🏃</div><div><div class="hval">47 <span class="hunit">min</span></div><div class="hlbl">Active</div><div class="htrend" style="color:var(--blue);">→ On track</div></div></div>
          <div class="hcard"><div class="hico" style="background:var(--amber-s);">😴</div><div><div class="hval">7.2 <span class="hunit">hrs</span></div><div class="hlbl">Sleep</div><div class="htrend" style="color:var(--green);">↑ Good</div></div></div>
        </div>
        <div class="sec">Today's Plan <span class="sec-a" id="h-ex-badge" onclick="patGoTo('exercises')">→</span></div>
        <div class="card" style="padding:11px;"><div id="h-ex-chips" style="display:flex;gap:7px;overflow-x:auto;padding-bottom:2px;-webkit-overflow-scrolling:touch;"></div></div>
        <div class="sec">Daily Check-in</div>
        <div class="card">
          <div style="margin-bottom:14px;">
            <div class="fb" style="margin-bottom:7px;"><span style="font-size:13px;font-weight:700;color:var(--text);">Pain Level</span><span id="pain-label" style="font-size:11px;color:var(--muted);">Tap to rate</span></div>
            <div class="pain-scale">
              <button class="pb" style="background:#dcfce7;color:#16a34a;" onclick="setPain(0,this)">0</button>
              <button class="pb" style="background:#d1fae5;color:#059669;" onclick="setPain(1,this)">1</button>
              <button class="pb" style="background:#fef3c7;color:#d97706;" onclick="setPain(2,this)">2</button>
              <button class="pb" style="background:#fed7aa;color:#ea580c;" onclick="setPain(3,this)">3</button>
              <button class="pb" style="background:#fecaca;color:#dc2626;" onclick="setPain(4,this)">4</button>
              <button class="pb" style="background:#fee2e2;color:#b91c1c;" onclick="setPain(5,this)">5</button>
            </div>
          </div>
          <div style="font-size:13px;font-weight:700;color:var(--text);margin-bottom:7px;">How are you feeling?</div>
          <div class="mood-row">
            <button class="mbtn" onclick="setMood('😊',this)">😊</button>
            <button class="mbtn" onclick="setMood('😐',this)">😐</button>
            <button class="mbtn" onclick="setMood('😔',this)">😔</button>
            <button class="mbtn" onclick="setMood('😤',this)">😤</button>
            <button class="mbtn" onclick="setMood('💪',this)">💪</button>
          </div>
        </div>
        <div class="sec">Water Intake <span class="sec-a" id="water-lbl">0/8</span></div>
        <div class="card"><div class="wgrid" id="water-grid"></div></div>
        <div class="sec">Medications</div>
        <div class="card" id="med-list"></div>
        <div class="sec">Notifications</div>
        <div class="card" id="home-notif-card">
          <div style="color:var(--muted);font-size:12px;text-align:center;padding:8px 0;">Loading…</div>
        </div>
        <div class="emgbtn" onclick="callEmergency()">
          <div class="emgico"><svg viewBox="0 0 24 24"><path d="M22 16.92v3a2 2 0 01-2.18 2 19.79 19.79 0 01-8.63-3.07 19.5 19.5 0 01-6-6 19.79 19.79 0 01-3.07-8.67A2 2 0 014.11 2h3a2 2 0 012 1.72c.127.96.361 1.903.7 2.81a2 2 0 01-.45 2.11L8.09 9.91a16 16 0 006 6l1.27-1.27a2 2 0 012.11-.45 12.84 12.84 0 002.81.7A2 2 0 0122 16.92z"/></svg></div>
          <div><div style="font-size:13px;font-weight:800;color:#991b1b;">Emergency Contact</div><div style="font-size:11px;color:var(--red);margin-top:2px;" id="emg-sub">Tap to call</div></div>
          <div style="margin-left:auto;font-size:24px;color:var(--red);">›</div>
        </div>
      </div>
    </div>

    <!-- EXERCISES -->
    <div class="p-screen" id="ps-exercises">
      <div class="hero" style="padding:16px 18px 14px;">
        <div class="hero-z">
          <div class="fb">
            <div><div class="h-eye">Physiotherapy</div><div class="h-title" style="font-size:21px;">Exercise Program</div></div>
            <div style="text-align:right;"><div style="font-size:24px;font-weight:800;color:#fff;"><span id="ex-done-cnt">0</span><span style="opacity:.4;font-size:15px;">/<span id="ex-tot-cnt">0</span></span></div><div style="font-size:9px;color:rgba(255,255,255,0.45);text-transform:uppercase;">Done Today</div></div>
          </div>
        </div>
      </div>
      <div class="lvl-tabs">
        <button class="ltab active" onclick="setExLevel('Beginner',this)">🟢 Beginner <span class="lcnt" style="background:#dcfce7;color:#16a34a;" id="cnt-B">0</span></button>
        <button class="ltab" onclick="setExLevel('Intermediate',this)">🟡 Intermediate <span class="lcnt" style="background:#fef3c7;color:#d97706;" id="cnt-I">0</span></button>
        <button class="ltab" onclick="setExLevel('Advanced',this)">🔴 Advanced <span class="lcnt" style="background:#fee2e2;color:#dc2626;" id="cnt-A">0</span></button>
        <button class="ltab" onclick="setExLevel('All',this)">All</button>
      </div>
      <div class="ex-scroll" id="ex-scroll"></div>
    </div>

    <!-- AI GUIDE -->
    <div class="p-screen" id="ps-ai" style="flex-direction:column;">
      <div class="hero" style="padding:16px 18px 18px;">
        <div class="hero-z"><div class="h-eye">AI-Powered</div><div class="h-title" style="font-size:21px;">Rehab Assistant 🧠</div><div class="h-sub">Evidence-based SCI guidance, 24/7</div></div>
      </div>
      <div style="flex:1;overflow-y:auto;padding:14px;-webkit-overflow-scrolling:touch;" id="chat-scroll">
        <div style="display:flex;gap:5px;flex-wrap:wrap;margin-bottom:12px;">
          <div class="ai-sug" onclick="injectChat('How is my recovery going?')">My recovery 📊</div>
          <div class="ai-sug" onclick="injectChat('What exercises should I focus on today?')">Today's focus 💪</div>
          <div class="ai-sug" onclick="injectChat('Spasticity management tips')">Spasticity 🤔</div>
          <div class="ai-sug" onclick="injectChat('Pain management advice for SCI')">Pain tips 💊</div>
        </div>
        <div class="chat-wrap" id="chat-msgs"></div>
      </div>
      <div class="chat-bar">
        <textarea class="chat-inp" id="chat-inp" placeholder="Ask about your recovery…" rows="1" onkeydown="if(event.key==='Enter'&&!event.shiftKey){event.preventDefault();sendChat();}"></textarea>
        <button class="chat-send" onclick="sendChat()"><svg viewBox="0 0 24 24"><line x1="22" y1="2" x2="11" y2="13"/><polygon points="22 2 15 22 11 13 2 9 22 2"/></svg></button>
      </div>
    </div>

    <!-- GOALS -->
    <div class="p-screen" id="ps-goals">
      <div class="hero" style="padding:16px 18px 18px;"><div class="hero-z"><div class="h-eye">Recovery Journey</div><div class="h-title" style="font-size:21px;">Goals & Milestones</div><div class="h-sub" id="ms-count">0 of 7 achieved</div></div></div>
      <div class="sb">
        <div class="sec">Weekly Streak 🔥</div>
        <div class="card"><div class="streak-grid" id="streak-grid"></div></div>
        <div class="sec">Recovery Progress</div>
        <div class="card" id="prog-card"></div>
        <div class="sec">Milestones</div>
        <div class="card" id="ms-list"></div>
        <div class="sec">Progress Chart</div>
        <div class="card"><canvas id="goal-chart" style="height:150px;max-height:150px;"></canvas></div>
      </div>
    </div>

    <!-- APPOINTMENTS -->
    <div class="p-screen" id="ps-appointments">
      <div class="hero" style="padding:16px 18px 18px;"><div class="hero-z"><div class="h-eye">My Schedule</div><div class="h-title" style="font-size:21px;">Appointments</div></div></div>
      <div class="sb">
        <div class="sec">Upcoming Sessions</div>
        <div id="appt-list"></div>
        <div class="sec">Care Team</div>
        <div class="card" id="care-team"></div>
      </div>
    </div>

    <!-- MESSAGES -->
    <div class="p-screen" id="ps-messages">
      <div class="hero" style="padding:16px 18px 18px;"><div class="hero-z"><div class="h-eye">Inbox</div><div class="h-title" style="font-size:21px;">Messages</div><div class="h-sub">Secure messages from your care team</div></div></div>
      <div class="sb" id="messages-list">
        <div style="color:var(--muted);font-size:13px;text-align:center;padding:30px;">Loading messages…</div>
      </div>
    </div>

    <!-- PROFILE -->
    <div class="p-screen" id="ps-profile">
      <div class="prof-hero">
        <div class="profava" id="prof-ava" style="background:#2563eb;">JM</div>
        <div class="profname" id="prof-name">—</div>
        <div class="profsub" id="prof-sub">—</div>
        <div class="h-badge" style="justify-content:center;margin-top:9px;"><span class="h-bdot"></span><span class="h-btxt">Active Rehabilitation</span></div>
      </div>
      <div class="sb">
        <div class="sec">My Info</div>
        <div class="card" id="prof-info"></div>
        <div class="sec">Change Password</div>
        <div class="pw-form">
          <input type="password" id="pw-current" placeholder="Current password">
          <input type="password" id="pw-new" placeholder="New password">
          <input type="password" id="pw-confirm" placeholder="Confirm new password">
          <button onclick="changePassword()">Update Password</button>
        </div>
        <div class="sec">Settings</div>
        <div class="card">
          <div class="stitem" onclick="toast('Notifications configured','info')"><div class="stico" style="background:var(--amber-s);">🔔</div><div><div class="stname">Notifications</div><div class="stsub">Exercise reminders, alerts</div></div><span class="starrow">›</span></div>
          <div class="stitem" onclick="toast('Privacy settings — HIPAA Compliant','info')"><div class="stico" style="background:var(--blue-s);">🔒</div><div><div class="stname">Privacy & Security</div><div class="stsub">HIPAA compliant · Encrypted</div></div><span class="starrow">›</span></div>
          <div class="stitem" onclick="downloadReport()"><div class="stico" style="background:#ede9fe;">📤</div><div><div class="stname">Export Recovery Report</div><div class="stsub">Download your progress data</div></div><span class="starrow">›</span></div>
          <div class="stitem" onclick="toast('NeuroPath v2.0 · HIPAA Compliant','info')"><div class="stico" style="background:var(--bg);">ℹ️</div><div><div class="stname">About NeuroPath</div><div class="stsub">v2.0 · Connected to Admin DB</div></div><span class="starrow">›</span></div>
        </div>
        <button class="logout-btn" onclick="doLogout()">Sign Out</button>
      </div>
    </div>

    <!-- NOTIFICATIONS -->
    <div class="p-screen" id="ps-notifs">
      <div class="hero" style="padding:16px 18px 18px;"><div class="hero-z"><div class="h-eye">Inbox</div><div class="h-title" style="font-size:21px;">Notifications</div></div></div>
      <div class="sb">
        <div class="sec">Today <span class="sec-a" onclick="clearNotifs()">Clear all</span></div>
        <div class="card" id="notif-list-today"></div>
        <div class="sec">Earlier</div>
        <div class="card" id="notif-list-yest"></div>
      </div>
    </div>
  </div>

  <nav class="p-nav">
    <button class="p-nav-btn active" id="pnav-home" onclick="patGoTo('home')"><div class="p-nav-ico"><svg viewBox="0 0 24 24"><path d="M3 12L12 3L21 12V21H15V15H9V21H3V12Z"/></svg></div><span class="p-nav-lbl">Home</span></button>
    <button class="p-nav-btn" id="pnav-exercises" onclick="patGoTo('exercises')"><div class="p-nav-ico"><svg viewBox="0 0 24 24"><circle cx="18.5" cy="5.5" r="2.5"/><circle cx="5.5" cy="18.5" r="2.5"/><path d="M2 12h4l4 5 4-10 4 5h4"/></svg></div><span class="p-nav-lbl">Exercises</span></button>
    <button class="p-nav-btn" id="pnav-ai" onclick="patGoTo('ai')"><div class="p-nav-ico"><svg viewBox="0 0 24 24"><path d="M21 15a2 2 0 01-2 2H7l-4 4V5a2 2 0 012-2h14a2 2 0 012 2z"/></svg></div><span class="p-nav-lbl">AI Guide</span></button>
    <button class="p-nav-btn" id="pnav-goals" onclick="patGoTo('goals')"><div class="p-nav-ico"><svg viewBox="0 0 24 24"><circle cx="12" cy="8" r="6"/><path d="M15.477 12.89L17 22l-5-3-5 3 1.523-9.11"/></svg></div><span class="p-nav-lbl">Goals</span></button>
    <button class="p-nav-btn" id="pnav-appointments" onclick="patGoTo('appointments')">
      <div class="p-nav-ico" style="position:relative;"><svg viewBox="0 0 24 24"><rect x="3" y="4" width="18" height="18" rx="2"/><line x1="16" y1="2" x2="16" y2="6"/><line x1="8" y1="2" x2="8" y2="6"/><line x1="3" y1="10" x2="21" y2="10"/></svg><span class="p-nav-badge" id="appt-badge" style="display:none;">0</span></div>
      <span class="p-nav-lbl">Schedule</span>
    </button>
  </nav>
</div>

<!-- ══ ADMIN APP ══ -->
<div id="adm-app">
  <div class="adm-topbar">
    <div class="adm-tb-brand"><span class="adm-tb-dot"></span>NeuroPath Admin</div>
    <span style="font-size:11px;color:var(--adm-muted);font-family:'IBM Plex Mono',monospace;" id="adm-user-label">—</span>
    <div class="adm-tb-right">
      <div class="adm-status"><span class="adm-sdot"></span>SQLite · Live</div>
      <button class="adm-tb-logout" onclick="doLogout()">Sign Out</button>
    </div>
  </div>
  <div class="adm-body">
    <aside class="adm-sidebar">
      <div class="adm-snav-sec">Overview</div>
      <div class="adm-snav-item active" onclick="admGoTo('dashboard',this)"><svg viewBox="0 0 24 24"><path d="M3 12L12 3L21 12V21H15V15H9V21H3V12Z"/></svg>Dashboard</div>
      <div class="adm-snav-sec">Patients</div>
      <div class="adm-snav-item" onclick="admGoTo('patients',this)"><svg viewBox="0 0 24 24"><path d="M17 21v-2a4 4 0 00-4-4H5a4 4 0 00-4 4v2"/><circle cx="9" cy="7" r="4"/></svg>All Patients<span class="adm-snav-badge ab-blue" id="snav-pt">0</span></div>
      <div class="adm-snav-item" onclick="admGoTo('add-patient',this)"><svg viewBox="0 0 24 24"><circle cx="12" cy="12" r="10"/><path d="M12 8v8M8 12h8"/></svg>Register Patient</div>
      <div class="adm-snav-item" onclick="admGoTo('emergencies',this)"><svg viewBox="0 0 24 24"><path d="M10.29 3.86L1.82 18a2 2 0 001.71 3h16.94a2 2 0 001.71-3L13.71 3.86a2 2 0 00-3.42 0z"/></svg>Emergency Contacts<span class="adm-snav-badge ab-red" id="snav-crit">0</span></div>
      <div class="adm-snav-sec">Clinical</div>
      <div class="adm-snav-item" onclick="admGoTo('exercises',this)"><svg viewBox="0 0 24 24"><circle cx="18.5" cy="5.5" r="2.5"/><circle cx="5.5" cy="18.5" r="2.5"/><path d="M2 12h4l4 5 4-10 4 5h4"/></svg>Exercise Library<span class="adm-snav-badge ab-blue" id="snav-ex">0</span></div>
      <div class="adm-snav-item" onclick="admGoTo('medications',this)"><svg viewBox="0 0 24 24"><path d="M19 14c1.49-1.46 3-3.21 3-5.5A5.5 5.5 0 0016.5 3c-1.76 0-3 .5-4.5 2-1.5-1.5-2.74-2-4.5-2A5.5 5.5 0 002 8.5c0 2.3 1.5 4.05 3 5.5l7 7 7-7z"/></svg>Medications<span class="adm-snav-badge ab-green" id="snav-med">0</span></div>
      <div class="adm-snav-item" onclick="admGoTo('progress',this)"><svg viewBox="0 0 24 24"><polyline points="23 6 13.5 15.5 8.5 10.5 1 18"/></svg>Progress Reports</div>
      <div class="adm-snav-item" onclick="admGoTo('appointments',this)"><svg viewBox="0 0 24 24"><rect x="3" y="4" width="18" height="18" rx="2"/><line x1="16" y1="2" x2="16" y2="6"/><line x1="8" y1="2" x2="8" y2="6"/><line x1="3" y1="10" x2="21" y2="10"/></svg>Appointments</div>
      <div class="adm-snav-item" onclick="admGoTo('messaging',this)"><svg viewBox="0 0 24 24"><path d="M21 15a2 2 0 01-2 2H7l-4 4V5a2 2 0 012-2h14a2 2 0 012 2z"/></svg>Patient Messages</div>
      <div class="adm-snav-sec">System</div>
      <div class="adm-snav-item" onclick="admGoTo('activity',this)"><svg viewBox="0 0 24 24"><path d="M14 2H6a2 2 0 00-2 2v16a2 2 0 002 2h12a2 2 0 002-2V8z"/></svg>Activity Log</div>
    </aside>
    
    <main class="adm-main">
      <!-- DASHBOARD -->
      <div class="adm-sec active" id="adm-dashboard">
        <div class="adm-ph">
          <div><div class="adm-pt">Clinical Dashboard</div><div class="adm-ps" id="dash-date">—</div></div>
          <div class="adm-acts">
            <button class="abtn abtn-ghost abtn-sm" onclick="exportCSV()"><svg viewBox="0 0 24 24"><path d="M21 15v4a2 2 0 01-2 2H5a2 2 0 01-2-2v-4"/><polyline points="7 10 12 15 17 10"/><line x1="12" y1="15" x2="12" y2="3"/></svg>Export CSV</button>
            <button class="abtn abtn-primary abtn-sm" onclick="admGoTo('add-patient',null)"><svg viewBox="0 0 24 24"><path d="M12 8v8M8 12h8"/></svg>New Patient</button>
          </div>
        </div>
        <div class="adm-sgrid">
          <div class="astat sc-blue"><div class="astat-l">Total Patients</div><div class="astat-v" id="st-total">0</div><div class="astat-t" id="st-total-t">—</div></div>
          <div class="astat sc-green"><div class="astat-l">Active Rehab</div><div class="astat-v" id="st-active">0</div><div class="astat-t">In treatment</div></div>
          <div class="astat sc-yellow"><div class="astat-l">Avg Recovery</div><div class="astat-v" id="st-rec">0%</div><div class="astat-t" style="color:var(--adm-warn);">↑ improving</div></div>
          <div class="astat sc-red"><div class="astat-l">Critical Alerts</div><div class="astat-v" id="st-crit">0</div><div class="astat-t" style="color:var(--adm-red);">Needs attention</div></div>
        </div>
        <div class="adm-g65">
          <div class="adm-card"><div class="adm-ch"><div class="adm-ct">Recovery Trends</div><div class="adm-cm">8 weeks</div></div><div class="adm-cb" style="height:200px;"><canvas id="ch-rec"></canvas></div></div>
          <div class="adm-card"><div class="adm-ch"><div class="adm-ct">Injury Distribution</div></div><div class="adm-cb" style="height:200px;"><canvas id="ch-inj"></canvas></div></div>
        </div>
        <div class="adm-card"><div class="adm-ch"><div class="adm-ct">Patient Overview</div><button class="abtn abtn-ghost abtn-sm" onclick="admGoTo('patients',null)">View All →</button></div><div class="adm-tw"><table class="adm-t"><thead><tr><th>Patient</th><th>Injury</th><th>AIS</th><th>Week</th><th>Recovery</th><th>Status</th><th>Actions</th></tr></thead><tbody id="dash-pt-tbody"></tbody></table></div></div>
        <div class="adm-g2">
          <div class="adm-card"><div class="adm-ch"><div class="adm-ct">Motor Domain Averages</div></div><div class="adm-cb" id="motor-bars"></div></div>
          <div class="adm-card"><div class="adm-ch"><div class="adm-ct">Activity Feed</div><div class="adm-cm" id="log-cnt-lbl">0 events</div></div><div style="max-height:210px;overflow-y:auto;padding:0 16px 12px;" id="dash-log"></div></div>
        </div>
      </div>

      <!-- PATIENTS -->
      <div class="adm-sec" id="adm-patients">
        <div class="adm-ph"><div><div class="adm-pt">All Patients</div><div class="adm-ps" id="pt-count-lbl">—</div></div><button class="abtn abtn-primary abtn-sm" onclick="admGoTo('add-patient',null)">+ Add</button></div>
        <div style="display:flex;gap:8px;margin-bottom:13px;">
          <input id="pt-search" style="flex:1;padding:7px 11px;background:var(--adm-surf);border:1px solid var(--adm-border);border-radius:6px;color:var(--adm-text);font-size:11px;font-family:Sora,sans-serif;" placeholder="Search patients…" oninput="renderPatients(this.value)">
          <select class="ainput" style="width:130px;" id="pt-filter-status" onchange="renderPatients()"><option value="">All Status</option><option>Active</option><option>Critical</option><option>Discharged</option></select>
        </div>
        <div class="adm-card"><div class="adm-tw"><table class="adm-t"><thead><tr><th>Patient</th><th>Age/Sex</th><th>Injury</th><th>AIS</th><th>Wk</th><th>Recovery</th><th>Status</th><th>Actions</th></tr></thead><tbody id="pt-tbody"></tbody></table></div></div>
      </div>

      <!-- ADD PATIENT -->
      <div class="adm-sec" id="adm-add-patient">
        <div class="adm-ph"><div><div class="adm-pt">Register New Patient</div></div><button class="abtn abtn-ghost abtn-sm" onclick="admGoTo('patients',null)">← Back</button></div>
        <div class="aform-sec"><div class="aform-title">Personal Information</div>
          <div class="aform-row"><div class="afg"><label class="alabel">First Name *</label><input class="ainput" id="f-first" placeholder="John"></div><div class="afg"><label class="alabel">Last Name *</label><input class="ainput" id="f-last" placeholder="Mitchell"></div></div>
          <div class="aform-row"><div class="afg"><label class="alabel">Date of Birth *</label><input class="ainput" type="date" id="f-dob"></div><div class="afg"><label class="alabel">Gender</label><select class="ainput" id="f-gender"><option>Male</option><option>Female</option><option>Non-binary</option></select></div></div>
          <div class="aform-row"><div class="afg"><label class="alabel">Phone</label><input class="ainput" id="f-phone" placeholder="+1 555-000-0000"></div><div class="afg"><label class="alabel">Email</label><input class="ainput" type="email" id="f-email"></div></div>
        </div>
        <div class="aform-sec"><div class="aform-title">SCI Clinical Details</div>
          <div class="aform-row"><div class="afg"><label class="alabel">Injury Level *</label><select class="ainput" id="f-injury"><option>C1-C4</option><option>C5-C8</option><option>T1-T6</option><option>T7-T12</option><option>L1-L5</option><option>S1-S5</option></select></div><div class="afg"><label class="alabel">AIS Classification</label><select class="ainput" id="f-ais"><option>AIS A</option><option>AIS B</option><option>AIS C</option><option>AIS D</option><option>AIS E</option></select></div></div>
          <div class="aform-row"><div class="afg"><label class="alabel">Therapist</label><select class="ainput" id="f-therapist"><option>Dr. Sarah Chen</option><option>Mark Rivera, PT</option><option>Dr. Priya Nair</option><option>James Wong, OT</option></select></div><div class="afg"><label class="alabel">Program</label><select class="ainput" id="f-program"><option>Acute Inpatient</option><option>Sub-acute Rehab</option><option>Outpatient PT</option><option>Home-based</option></select></div></div>
          <div class="afg"><label class="alabel">Recovery % (initial)</label><input class="ainput" type="number" id="f-rec" value="25" min="0" max="100"></div>
          <div class="afg"><label class="alabel">Clinical Notes</label><textarea class="ainput" id="f-notes" placeholder="ASIA scores, precautions, assistive devices…"></textarea></div>
        </div>
        <div class="aform-sec"><div class="aform-title">Emergency Contact</div>
          <div class="aform-row"><div class="afg"><label class="alabel">Name</label><input class="ainput" id="f-ec-name" placeholder="Family member"></div><div class="afg"><label class="alabel">Phone</label><input class="ainput" id="f-ec-phone" placeholder="+1 555-000-0000"></div></div>
          <div class="afg"><label class="alabel">Relationship</label><input class="ainput" id="f-ec-rel" placeholder="Spouse, Parent…"></div>
        </div>
        <div class="aform-sec"><div class="aform-title">Patient Login Credentials</div>
          <div class="aform-row"><div class="afg"><label class="alabel">Login Email *</label><input class="ainput" id="f-login-email" type="email" placeholder="patient@email.com"></div><div class="afg"><label class="alabel">Password *</label><input class="ainput" id="f-login-pass" type="text" placeholder="Set initial password" value="rehab1234"></div></div>
        </div>
        <div style="display:flex;gap:9px;justify-content:flex-end;">
          <button class="abtn abtn-ghost" onclick="admGoTo('patients',null)">Cancel</button>
          <button class="abtn abtn-primary" onclick="savePatient()">Register Patient</button>
        </div>
      </div>

      <!-- EXERCISES -->
      <div class="adm-sec" id="adm-exercises">
        <div class="adm-ph"><div><div class="adm-pt">Exercise Library</div><div class="adm-ps">Live-synced to patient app · Changes take effect immediately</div></div><button class="abtn abtn-primary abtn-sm" onclick="openExModal()">+ Add Exercise</button></div>
        <div class="adm-card"><div class="adm-tw"><table class="adm-t"><thead><tr><th>Exercise</th><th>Category</th><th>Difficulty</th><th>Duration</th><th>Muscles</th><th>Active</th><th>Actions</th></tr></thead><tbody id="ex-tbody"></tbody></table></div></div>
      </div>

      <!-- MEDICATIONS -->
      <div class="adm-sec" id="adm-medications">
        <div class="adm-ph"><div><div class="adm-pt">Medication Management</div><div class="adm-ps">Prescribe & manage patient medications · Synced to patient app</div></div><button class="abtn abtn-primary abtn-sm" onclick="openMedModal()">+ Prescribe Medication</button></div>
        <div style="display:flex;gap:8px;margin-bottom:13px;">
          <select class="ainput" style="width:200px;" id="med-filter-patient" onchange="renderAdminMeds()">
            <option value="">All Patients</option>
          </select>
          <select class="ainput" style="width:130px;" id="med-filter-status" onchange="renderAdminMeds()">
            <option value="">All Status</option><option>Active</option><option>Discontinued</option>
          </select>
        </div>
        <div class="adm-card"><div class="adm-tw"><table class="adm-t"><thead><tr><th>Patient</th><th>Medication</th><th>Dose</th><th>Frequency</th><th>Purpose</th><th>Status</th><th>Actions</th></tr></thead><tbody id="med-tbody"></tbody></table></div></div>
      </div>

      <!-- PROGRESS -->
      <div class="adm-sec" id="adm-progress">
        <div class="adm-ph"><div><div class="adm-pt">Progress Reports</div></div><button class="abtn abtn-ghost abtn-sm" onclick="exportCSV()">Export</button></div>
        <div class="adm-card"><div class="adm-tw"><table class="adm-t"><thead><tr><th>Patient</th><th>Level</th><th>Wk</th><th>Upper Limb</th><th>Trunk</th><th>Fine Motor</th><th>Sensory</th><th>Overall</th><th>Edit</th></tr></thead><tbody id="prog-tbody"></tbody></table></div></div>
      </div>

      <!-- APPOINTMENTS -->
      <div class="adm-sec" id="adm-appointments">
        <div class="adm-ph"><div><div class="adm-pt">Appointments</div><div class="adm-ps">Synced to patient app schedule</div></div><button class="abtn abtn-primary abtn-sm" onclick="openApptModal()">+ Schedule</button></div>
        <div class="adm-card"><div class="adm-tw"><table class="adm-t"><thead><tr><th>Patient</th><th>Type</th><th>Date</th><th>Time</th><th>Therapist</th><th>Mode</th><th>Status</th><th>Actions</th></tr></thead><tbody id="appt-tbody"></tbody></table></div></div>
      </div>

      <!-- MESSAGING -->
      <div class="adm-sec" id="adm-messaging">
        <div class="adm-ph"><div><div class="adm-pt">Patient Messages</div><div class="adm-ps">Send notifications & messages to patients</div></div></div>
        <div class="adm-g2">
          <div>
            <div class="adm-card"><div class="adm-ch"><div class="adm-ct">Send Message</div></div>
              <div class="adm-cb">
                <div class="afg"><label class="alabel">Patient</label><select class="ainput" id="msg-to-patient" style="width:100%;"></select></div>
                <div class="afg"><label class="alabel">Category</label><select class="ainput" id="msg-category"><option>General</option><option>Appointment</option><option>Exercise Update</option><option>Medication</option><option>Alert</option></select></div>
                <div class="afg"><label class="alabel">Message</label><textarea class="ainput" id="msg-body" placeholder="Type your message to the patient…" style="min-height:80px;"></textarea></div>
                <button class="abtn abtn-primary" style="width:100%;" onclick="sendAdminMessage()">Send Message</button>
              </div>
            </div>
          </div>
          <div>
            <div class="adm-card"><div class="adm-ch"><div class="adm-ct">Recent Messages</div></div>
              <div style="padding:12px;max-height:400px;overflow-y:auto;" id="admin-msg-list">
                <div style="color:var(--adm-muted);font-size:12px;text-align:center;padding:20px;">No messages yet.</div>
              </div>
            </div>
          </div>
        </div>
      </div>

      <!-- EMERGENCIES -->
      <div class="adm-sec" id="adm-emergencies">
        <div class="adm-ph"><div><div class="adm-pt">Emergency Contacts</div></div></div>
        <div class="adm-card"><div class="adm-tw"><table class="adm-t"><thead><tr><th>Patient</th><th>Status</th><th>Injury</th><th>EC Name</th><th>EC Phone</th><th>Relationship</th><th>Action</th></tr></thead><tbody id="emg-tbody"></tbody></table></div></div>
      </div>

      <!-- ACTIVITY -->
      <div class="adm-sec" id="adm-activity">
        <div class="adm-ph"><div><div class="adm-pt">Activity Log</div></div><button class="abtn abtn-ghost abtn-sm" onclick="clearLog()">Clear</button></div>
        <div class="adm-card"><div style="padding:16px;max-height:580px;overflow-y:auto;" id="full-log"></div></div>
      </div>
    </main>
  </div>
</div>

<!-- ADMIN MODALS -->

<!-- Exercise Modal -->
<div class="amodal-bg" id="modal-ex">
  <div class="amodal" style="width:580px;">
    <div class="amodal-h"><div class="amodal-t" id="modal-ex-title">Add Exercise</div><button class="amodal-x" onclick="closeAdmModal('modal-ex')">×</button></div>
    <div class="amodal-b">
      <input type="hidden" id="ex-edit-id">
      <div class="aform-row"><div class="afg"><label class="alabel">Name *</label><input class="ainput" id="ex-name" placeholder="e.g. Biceps Curl C5"></div><div class="afg"><label class="alabel">Category</label><select class="ainput" id="ex-cat"><option>Upper Limb</option><option>Trunk</option><option>Lower Limb</option><option>Respiratory</option><option>Fine Motor</option><option>Neuroplasticity</option><option>Wheelchair Skills</option><option>Transfer Training</option></select></div></div>
      <div class="aform-row"><div class="afg"><label class="alabel">Difficulty</label><select class="ainput" id="ex-diff"><option>Beginner</option><option>Intermediate</option><option>Advanced</option></select></div><div class="afg"><label class="alabel">Duration (min)</label><input class="ainput" type="number" id="ex-dur" value="10" min="1" max="60"></div></div>
      <div class="afg"><label class="alabel">Target Muscles</label><input class="ainput" id="ex-target" placeholder="e.g. Biceps brachii (C5)"></div>
      <div class="afg"><label class="alabel">Instructions *</label><textarea class="ainput" id="ex-instr" placeholder="Step-by-step instructions…" style="min-height:100px;"></textarea></div>
      <div class="aform-row"><div class="afg"><label class="alabel">Emoji</label><input class="ainput" id="ex-emoji" placeholder="💪" value="💪" style="font-size:18px;"></div><div class="afg" style="display:flex;align-items:flex-end;"><label style="display:flex;align-items:center;gap:7px;cursor:pointer;font-size:12px;color:var(--adm-muted);"><input type="checkbox" id="ex-active" checked style="width:14px;height:14px;"> Active (visible to patients)</label></div></div>
    </div>
    <div class="amodal-f"><button class="abtn abtn-ghost" onclick="closeAdmModal('modal-ex')">Cancel</button><button class="abtn abtn-primary" onclick="saveExercise()">Save Exercise</button></div>
  </div>
</div>

<!-- Appointment Modal -->
<div class="amodal-bg" id="modal-appt">
  <div class="amodal">
    <div class="amodal-h"><div class="amodal-t">Schedule Appointment</div><button class="amodal-x" onclick="closeAdmModal('modal-appt')">×</button></div>
    <div class="amodal-b">
      <div class="afg"><label class="alabel">Patient *</label><select class="ainput" id="appt-pat" style="width:100%;"></select></div>
      <div class="aform-row"><div class="afg"><label class="alabel">Type</label><select class="ainput" id="appt-type"><option>Physiotherapy</option><option>Neurology Review</option><option>Occupational Therapy</option><option>Psychology</option><option>ASIA Assessment</option><option>Pain Management</option><option>Respiratory Therapy</option></select></div><div class="afg"><label class="alabel">Mode</label><select class="ainput" id="appt-mode"><option>In-Person</option><option>Telehealth</option><option>Home Visit</option></select></div></div>
      <div class="aform-row"><div class="afg"><label class="alabel">Date *</label><input class="ainput" type="date" id="appt-date"></div><div class="afg"><label class="alabel">Time *</label><input class="ainput" type="time" id="appt-time"></div></div>
      <div class="afg"><label class="alabel">Therapist</label><select class="ainput" id="appt-ther"><option>Dr. Sarah Chen</option><option>Mark Rivera, PT</option><option>Dr. Priya Nair</option><option>James Wong, OT</option></select></div>
    </div>
    <div class="amodal-f"><button class="abtn abtn-ghost" onclick="closeAdmModal('modal-appt')">Cancel</button><button class="abtn abtn-primary" onclick="saveAppt()">Schedule</button></div>
  </div>
</div>

<!-- Medication Modal -->
<div class="amodal-bg" id="modal-med">
  <div class="amodal">
    <div class="amodal-h"><div class="amodal-t" id="modal-med-title">Prescribe Medication</div><button class="amodal-x" onclick="closeAdmModal('modal-med')">×</button></div>
    <div class="amodal-b">
      <input type="hidden" id="med-edit-id">
      <div class="afg"><label class="alabel">Patient *</label><select class="ainput" id="med-patient" style="width:100%;"></select></div>
      <div class="aform-row"><div class="afg"><label class="alabel">Medication Name *</label><input class="ainput" id="med-name" placeholder="e.g. Baclofen"></div><div class="afg"><label class="alabel">Dose</label><input class="ainput" id="med-dose" placeholder="e.g. 10mg"></div></div>
      <div class="aform-row"><div class="afg"><label class="alabel">Frequency</label><select class="ainput" id="med-freq"><option>1× daily</option><option>2× daily</option><option>3× daily</option><option>As needed</option><option>Weekly</option></select></div><div class="afg"><label class="alabel">Status</label><select class="ainput" id="med-status"><option>Active</option><option>Discontinued</option></select></div></div>
      <div class="afg"><label class="alabel">Purpose / Notes</label><input class="ainput" id="med-purpose" placeholder="e.g. Spasticity management"></div>
    </div>
    <div class="amodal-f"><button class="abtn abtn-ghost" onclick="closeAdmModal('modal-med')">Cancel</button><button class="abtn abtn-primary" onclick="saveMedication()">Save</button></div>
  </div>
</div>

<!-- Patient Detail Modal -->
<div class="amodal-bg" id="modal-pt-detail">
  <div class="amodal" style="width:580px;">
    <div class="amodal-h"><div class="amodal-t" id="mpd-title">Patient Detail</div><button class="amodal-x" onclick="closeAdmModal('modal-pt-detail')">×</button></div>
    <div class="amodal-b" id="mpd-body"></div>
    <div class="amodal-f">
      <button class="abtn abtn-ghost" onclick="closeAdmModal('modal-pt-detail')">Close</button>
      <button class="abtn abtn-ghost abtn-sm" id="mpd-edit-btn">Edit Recovery %</button>
      <button class="abtn abtn-danger abtn-sm" id="mpd-del-btn">Delete Patient</button>
    </div>
  </div>
</div>

<!-- VIDEO EXERCISE MODAL -->
<div class="vmodal-bg" id="vmodal-bg" onclick="closeVidModal(event)">
  <div class="vmodal" id="vmodal">
    <div class="drag-h" onclick="closeVidModalDirect()"></div>
    <div class="vmplayer">
      <div class="vmplayer-bg"></div>
      <div class="vmpov" id="vmpov">
        <div class="vmpplay" onclick="startTimer()"><svg width="22" height="22" viewBox="0 0 24 24" fill="white"><polygon points="5 3 19 12 5 21 5 3"/></svg></div>
        <div class="vmptitle" id="vmp-name">Exercise</div>
        <div class="vmpsub" id="vmp-cat">Category</div>
      </div>
      <div class="timer-view" id="timer-view">
        <div class="tnum" id="tnum">00:00</div>
        <div class="tbtns">
          <button class="tbtn" id="t-play-btn" onclick="toggleTimer()">⏸</button>
          <button class="tbtn" onclick="resetTimer()">↺</button>
          <button class="tbtn" onclick="closeVidModalDirect()">✕</button>
        </div>
      </div>
    </div>
    <div class="vmbody">
      <div class="vmtitle" id="vm-title">—</div>
      <div class="vmtags" id="vm-tags"></div>
      <div class="reps-box"><div><div style="font-size:10px;font-weight:700;color:var(--muted);text-transform:uppercase;letter-spacing:0.5px;">Sets × Reps</div><div class="repsnum" id="reps-num">3 × 10</div></div><div class="repsadj"><button class="repbtn" style="background:var(--border);color:var(--muted);" onclick="adjustReps(-1)">−</button><button class="repbtn" style="background:var(--blue);color:#fff;" onclick="adjustReps(1)">+</button></div></div>
      <div class="vm-instr" id="vm-instr">—</div>
      <div class="vm-actions">
        <button class="vm-done" onclick="completeExercise()">✓ Mark Complete</button>
        <button class="vm-skip" onclick="closeVidModalDirect()">Skip</button>
      </div>
    </div>
  </div>
</div>

<div class="toast-wrap" id="toast-wrap"></div>

<script>
'use strict';

// ═══════════ STATE ═══════════
let DB, CHARTS={}, LOG=[], currentRole=null, currentUser=null;
let exState={}, waterCount=0, aiIdx=0, chatInited=false;
let currentExId=null, timerSecs=0, timerRunning=false, timerInt=null, currentReps=10;
let currentExLevel='Beginner', goalChartInst=null;

const LEVEL_COLORS={
  Beginner:{bg:'#dcfce7',text:'#16a34a'},
  Intermediate:{bg:'#fef3c7',text:'#d97706'},
  Advanced:{bg:'#fee2e2',text:'#dc2626'}
};

const THUMBS={
  'Upper Limb':'https://images.unsplash.com/photo-1571019613454-1cb2f99b2d8b?w=400&q=70',
  'Trunk':'https://images.unsplash.com/photo-1518611012118-696072aa579a?w=400&q=70',
  'Lower Limb':'https://images.unsplash.com/photo-1594737625785-a6cbdabd333c?w=400&q=70',
  'Respiratory':'https://images.unsplash.com/photo-1544367567-0f2fcb009e0b?w=400&q=70',
  'Fine Motor':'https://images.unsplash.com/photo-1520975696062-79a4f9ae9a7a?w=400&q=70',
  'Neuroplasticity':'https://images.unsplash.com/photo-1581056771107-24ca5f033842?w=400&q=70',
  'Wheelchair Skills':'https://images.unsplash.com/photo-1559827260-dc66d52bef19?w=400&q=70',
  'Transfer Training':'https://images.unsplash.com/photo-1571019613576-2b22c76fd955?w=400&q=70'
};

// ═══════════ DB HELPERS ═══════════
function qAll(sql, p=[]){
  try {
    const stmt = DB.prepare(sql);
    stmt.bind(p);
    const results = [];
    while(stmt.step()) results.push(stmt.getAsObject());
    stmt.free();
    return results;
  } catch(e) {
    console.warn('qAll', e);
    return [];
  }
}

function qOne(sql, p=[]){
  return qAll(sql, p)[0];
}

function run(sql, p=[]){
  try {
    DB.run(sql, p);
    return true;
  } catch(e) {
    console.warn('run', e);
    return false;
  }
}

function lastId(){
  const result = qOne('SELECT last_insert_rowid() as id');
  return result ? result.id : null;
}

// ═══════════ DB INIT ═══════════
async function initDB(){
  const SQL = await initSqlJs({
    locateFile: f => `https://cdnjs.cloudflare.com/ajax/libs/sql.js/1.10.2/${f}`
  });
  
  DB = new SQL.Database();
  
  // Create tables
  DB.run(`CREATE TABLE IF NOT EXISTS users(
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    email TEXT UNIQUE,
    password TEXT,
    role TEXT,
    patient_id INTEGER
  );`);
  
  DB.run(`CREATE TABLE IF NOT EXISTS patients(
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    first_name TEXT,
    last_name TEXT,
    dob TEXT,
    gender TEXT,
    phone TEXT,
    email TEXT,
    injury_level TEXT,
    ais TEXT,
    therapist TEXT,
    program TEXT,
    notes TEXT,
    status TEXT DEFAULT 'Active',
    recovery_pct INTEGER DEFAULT 30,
    upper_limb INTEGER DEFAULT 25,
    trunk INTEGER DEFAULT 20,
    fine_motor INTEGER DEFAULT 15,
    sensory INTEGER DEFAULT 10,
    week INTEGER DEFAULT 1,
    created_at TEXT
  );`);
  
  DB.run(`CREATE TABLE IF NOT EXISTS exercises(
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    name TEXT,
    category TEXT,
    difficulty TEXT,
    duration INTEGER,
    target TEXT,
    instructions TEXT,
    emoji TEXT,
    active INTEGER DEFAULT 1,
    created_at TEXT
  );`);
  
  DB.run(`CREATE TABLE IF NOT EXISTS appointments(
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    patient_id INTEGER,
    type TEXT,
    date TEXT,
    time TEXT,
    therapist TEXT,
    mode TEXT,
    status TEXT DEFAULT 'Scheduled'
  );`);
  
  DB.run(`CREATE TABLE IF NOT EXISTS emergency_contacts(
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    patient_id INTEGER,
    name TEXT,
    phone TEXT,
    relationship TEXT
  );`);
  
  DB.run(`CREATE TABLE IF NOT EXISTS medications(
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    patient_id INTEGER,
    name TEXT,
    dose TEXT,
    frequency TEXT,
    purpose TEXT,
    status TEXT DEFAULT 'Active',
    taken_today INTEGER DEFAULT 0
  );`);
  
  DB.run(`CREATE TABLE IF NOT EXISTS admin_users(
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    email TEXT UNIQUE,
    password TEXT,
    name TEXT,
    role TEXT
  );`);
  
  DB.run(`CREATE TABLE IF NOT EXISTS patient_messages(
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    patient_id INTEGER,
    from_admin INTEGER DEFAULT 1,
    sender_name TEXT,
    category TEXT,
    body TEXT,
    read_by_patient INTEGER DEFAULT 0,
    created_at TEXT
  );`);
  
  DB.run(`CREATE TABLE IF NOT EXISTS notifications(
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    patient_id INTEGER,
    type TEXT,
    message TEXT,
    read INTEGER DEFAULT 0,
    created_at TEXT
  );`);

  // Insert admin accounts
  run('INSERT OR IGNORE INTO admin_users(email,password,name,role) VALUES(?,?,?,?)',
    ['admin@neuropath.com', 'admin2024', 'Dr. Sarah Chen', 'Lead Neurologist']);
  run('INSERT OR IGNORE INTO admin_users(email,password,name,role) VALUES(?,?,?,?)',
    ['mark@neuropath.com', 'rehab2024', 'Mark Rivera, PT', 'Physiotherapist']);

  // Seed Patients
  const pts = [
    ['James', 'Mitchell', '1978-04-12', 'Male', '+1-555-0101', 'james@neuropath.com', 'C5-C8', 'AIS D', 'Mark Rivera, PT', 'Outpatient PT', 'Good voluntary motor control. Autonomic dysreflexia risk.', 'Active', 68, 68, 54, 41, 35, 14],
    ['Maria', 'Santos', '1985-09-23', 'Female', '+1-555-0202', 'maria@neuropath.com', 'T1-T6', 'AIS C', 'Mark Rivera, PT', 'Acute Inpatient', 'Improving trunk control. Neurogenic bowel program.', 'Active', 52, 45, 52, 28, 22, 10],
    ['Robert', 'Kim', '1962-11-30', 'Male', '+1-555-0303', 'robert@neuropath.com', 'L1-L5', 'AIS B', 'Dr. Priya Nair', 'Sub-acute Rehab', 'Partial lower limb sensation. Cauda equina involvement.', 'Active', 74, 78, 70, 62, 50, 8],
    ['Aisha', 'Okonkwo', '1991-06-14', 'Female', '+1-555-0404', 'aisha@neuropath.com', 'C1-C4', 'AIS A', 'Dr. Sarah Chen', 'Acute Inpatient', 'Ventilator-dependent. Pressure injury watch.', 'Critical', 22, 18, 15, 12, 8, 20],
    ['David', 'Chen', '1975-03-08', 'Male', '+1-555-0505', 'david@neuropath.com', 'T7-T12', 'AIS D', 'James Wong, OT', 'Outpatient PT', 'Strong recovery. Independent manual wheelchair.', 'Active', 61, 58, 63, 45, 38, 6],
  ];
  
  pts.forEach((p, i) => {
    run('INSERT OR IGNORE INTO patients(first_name,last_name,dob,gender,phone,email,injury_level,ais,therapist,program,notes,status,recovery_pct,upper_limb,trunk,fine_motor,sensory,week,created_at) VALUES(?,?,?,?,?,?,?,?,?,?,?,?,?,?,?,?,?,?,?)',
      [...p, new Date().toISOString()]);
    const pid = lastId() || i + 1;
    const loginEmail = p[5];
    run('INSERT OR IGNORE INTO users(email,password,role,patient_id) VALUES(?,?,?,?)',
      [loginEmail, `rehab${pid}000`, 'patient', pid]);
  });

  // Emergency contacts
  [
    [1, 'Linda Mitchell', '+1-555-1001', 'Spouse'],
    [2, 'Carlos Santos', '+1-555-2002', 'Brother'],
    [3, 'Ji-Young Kim', '+1-555-3003', 'Daughter'],
    [4, 'Emeka Okonkwo', '+1-555-4004', 'Father'],
    [5, 'Min Chen', '+1-555-5005', 'Spouse']
  ].forEach(ec => run('INSERT OR IGNORE INTO emergency_contacts(patient_id,name,phone,relationship) VALUES(?,?,?,?)', ec));

  // Medications
  [
    [1, 'Baclofen 10mg', '10mg', '3× daily', 'Spasticity management', 'Active'],
    [1, 'Gabapentin 300mg', '300mg', '2× daily', 'Neuropathic pain', 'Active'],
    [1, 'Vitamin D 2000IU', '2000IU', '1× daily', 'Bone health', 'Active'],
    [2, 'Baclofen 5mg', '5mg', '2× daily', 'Spasticity', 'Active'],
    [3, 'Gabapentin 600mg', '600mg', '3× daily', 'Neuropathic pain', 'Active'],
    [4, 'Clonazepam 0.5mg', '0.5mg', '2× daily', 'Muscle spasms', 'Active']
  ].forEach(m => run('INSERT OR IGNORE INTO medications(patient_id,name,dose,frequency,purpose,status) VALUES(?,?,?,?,?,?)',
    [m[0], m[1], m[2], m[3], m[4], m[5]]));

  // Exercises
  const exs = [
    ['Biceps Curl — Gravity Assisted', 'Upper Limb', 'Beginner', 12, 'Biceps brachii (C5)', 'Seated in wheelchair. Support wrist if needed. Flex elbow through available range using gravity. This is the foundational C5 movement. Perform slowly, control both directions. 3×10 reps each arm.', '💪', 1],
    ['Shoulder Depression — Pressure Relief', 'Upper Limb', 'Beginner', 8, 'Trapezius, Serratus anterior', 'CRITICAL for all SCI patients. Hands on armrests, push down to lift hips 2-3 inches. Hold 30 seconds. Must be done every 30 minutes to prevent pressure injuries. 10 reps per session.', '🙌', 1],
    ['Diaphragmatic Breathing', 'Respiratory', 'Beginner', 10, 'Diaphragm (C3-C5)', 'Supine or seated. Hand on abdomen. Inhale 4 seconds through nose, belly rising. Exhale 6 seconds pursed lips. For cervical SCI, this maintains respiratory capacity. 3 sets of 10.', '🫁', 1],
    ['Seated Trunk Balance', 'Trunk', 'Beginner', 12, 'Core stabilizers, erector spinae', 'Sit without backrest support. Hold 30s progressing to 60s. Reach forward then sideways. Use mirror for feedback. Foundation of all upper limb functional activity.', '⚖️', 1],
    ['Wrist Extension — Tenodesis Prep', 'Fine Motor', 'Beginner', 10, 'Wrist extensors (C6)', 'Critical for C6 functional grip. Lay forearm on surface. Extend wrist lifting hand. Release and repeat. This drives tenodesis grip. 3×15 reps.', '✋', 1],
    ['Triceps Strengthening — Table Push', 'Upper Limb', 'Intermediate', 15, 'Triceps brachii (C7)', 'Hands on table. Push to extend elbows, shifting weight onto arms. Enables transfers and wheelchair push-ups. Gravity-assisted first, progress to elastic band. 3×10.', '💪', 1],
    ['Wheelchair Propulsion Technique', 'Wheelchair Skills', 'Intermediate', 20, 'Rotator cuff, Triceps, Deltoids', 'Long smooth arc strokes — do NOT slap the rim. Semi-circular pattern. Practice flat then slopes. Proper technique prevents shoulder overuse injuries. 15 min continuous.', '🚀', 1],
    ['FES Cycling — Neuromuscular', 'Neuroplasticity', 'Intermediate', 20, 'Lower extremity muscles', 'Functional Electrical Stimulation cycling. Electrodes on quads, hamstrings, glutes. 20-minute session. Promotes neuroplasticity, cardiovascular health, prevents atrophy.', '⚡', 1],
    ['Hand Therapy — Putty Resistance', 'Fine Motor', 'Intermediate', 15, 'Hand intrinsics, flexors', 'Therapy putty (medium resistance). Squeeze, roll, pinch. Functional object manipulation. 3×2 min of each activity.', '🤌', 1],
    ['Standing Frame Protocol — KAFO', 'Lower Limb', 'Advanced', 25, 'Weight-bearing lower limbs', 'KAFO/standing frame: start 10 min, progress to 60 min/day. Benefits: bone density, cardiovascular, bowel function, spasticity reduction. Monitor BP closely.', '🏋️', 1],
    ['Overhead Reach — Scapular Stabilization', 'Upper Limb', 'Advanced', 15, 'Serratus anterior, Trapezius', 'Bilateral overhead reach against resistance band. Scapular setting first. Then reach. Strengthens stabilizers critical for wheelchair activities. 3×12.', '🙆', 1],
    ['Aquatic Therapy — Buoyancy Gait', 'Lower Limb', 'Advanced', 30, 'Full body — buoyancy assisted', 'Pool 32-34°C. Water reduces weight-bearing load, enables movement impossible on land. Gait training, ROM, strengthening. Waterproof catheter dressing required.', '🌊', 1],
  ];
  
  exs.forEach(e => run('INSERT OR IGNORE INTO exercises(name,category,difficulty,duration,target,instructions,emoji,active,created_at) VALUES(?,?,?,?,?,?,?,?,?)',
    [...e, new Date().toISOString()]));

  // Appointments
  [
    [1, 'Physiotherapy', '2026-03-04', '10:30', 'Mark Rivera, PT', 'In-Person'],
    [1, 'Neurology Review', '2026-03-08', '14:00', 'Dr. Sarah Chen', 'Telehealth'],
    [1, 'Seating & Mobility', '2026-03-15', '09:00', 'James Wong, OT', 'In-Person'],
    [2, 'ASIA Assessment', '2026-02-25', '09:00', 'Dr. Priya Nair', 'In-Person'],
    [4, 'Respiratory Therapy', '2026-02-28', '13:00', 'Dr. Sarah Chen', 'In-Person']
  ].forEach(a => run('INSERT OR IGNORE INTO appointments(patient_id,type,date,time,therapist,mode,status) VALUES(?,?,?,?,?,?,"Scheduled")', a));

  // Welcome messages
  [
    [1, 'Dr. Sarah Chen', 'General', 'Welcome to NeuroPath! Your recovery program is fully set up. Please complete your daily exercises and check-in.'],
    [1, 'Mark Rivera, PT', 'Exercise Update', 'Great progress on your upper limb exercises this week! Keep focusing on your pressure relief push-ups every 30 minutes.'],
    [2, 'Mark Rivera, PT', 'General', 'Hello Maria! Your trunk control exercises have been updated. Please start the Seated Trunk Balance daily.']
  ].forEach(m => run('INSERT OR IGNORE INTO patient_messages(patient_id,from_admin,sender_name,category,body,read_by_patient,created_at) VALUES(?,1,?,?,?,0,?)',
    [m[0], m[1], m[2], m[3], new Date().toISOString()]));

  // Notifications
  [
    [1, 'info', 'Your physiotherapy appointment is on March 4th at 10:30 AM.'],
    [1, 'success', '🏆 You\'ve completed Week 14 of your rehabilitation program!'],
    [2, 'info', 'New exercise added to your program: Seated Trunk Balance.']
  ].forEach(n => run('INSERT OR IGNORE INTO notifications(patient_id,type,message,created_at) VALUES(?,?,?,?)',
    [n[0], n[1], n[2], new Date().toISOString()]));

  // Init exercise states
  qAll('SELECT id FROM exercises WHERE active=1').forEach((ex, i) => {
    exState[ex.id] = i < 3 ? 'done' : i === 3 ? 'active' : 'todo';
  });

  const patients = qAll('SELECT id,email FROM patients');
  patients.forEach(p => {
    run('UPDATE users SET password=? WHERE patient_id=? AND role=?', [`rehab${p.id}000`, p.id, 'patient']);
  });

  document.getElementById('demo-creds').innerHTML = 
    '<div class="cred-box-title">Demo Patient Credentials</div>' +
    patients.slice(0,3).map(p => `<div class="cred-row">${p.email} · rehab${p.id}000</div>`).join('') +
    '<div class="cred-row" style="margin-top:6px;opacity:0.7;">Admin: admin@neuropath.com · admin2024</div>';
}

// ═══════════ TOAST ═══════════
function toast(msg, type = 'success'){
  const wrap = document.getElementById('toast-wrap');
  const el = document.createElement('div');
  el.className = `toast ${type}`;
  const icons = {success:'✓', error:'🚨', info:'ℹ️', warn:'⚠️'};
  el.innerHTML = `<span style="font-size:14px;">${icons[type] || '•'}</span><span style="flex:1;">${msg}</span>`;
  wrap.appendChild(el);
  setTimeout(() => el.style.opacity = '0', 3200);
  setTimeout(() => el.remove(), 3700);
}

// ═══════════ LOG ═══════════
function log(msg, color = '#2f81f7'){
  LOG.unshift({msg, color, time: new Date().toLocaleTimeString()});
  renderLog();
}

function renderLog(){
  const mini = document.getElementById('dash-log');
  const full = document.getElementById('full-log');
  const html = LOG.slice(0,100).map(l => 
    `<div class="alog-item"><span class="alog-time">${l.time}</span><span class="alog-dot" style="background:${l.color}"></span><span class="alog-msg">${l.msg}</span></div>`
  ).join('') || '<div style="color:var(--adm-muted);font-size:12px;text-align:center;padding:16px;">No activity yet</div>';
  if(mini) mini.innerHTML = html;
  if(full) full.innerHTML = html;
  const lbl = document.getElementById('log-cnt-lbl');
  if(lbl) lbl.textContent = `${LOG.length} events`;
}

function clearLog(){
  LOG = [];
  renderLog();
  toast('Log cleared', 'info');
}

// ═══════════ AUTH ═══════════
let loginRole = 'patient';

function setRole(role, el){
  loginRole = role;
  document.querySelectorAll('.role-tab').forEach(t => t.classList.remove('active'));
  el.classList.add('active');
  const isAdm = role === 'admin';
  document.getElementById('lc-title').textContent = isAdm ? 'Admin / Clinician Sign In' : 'Patient Sign In';
  document.getElementById('lc-sub').textContent = isAdm ? 'Access the clinical management dashboard.' : 'Access your personalised SCI rehabilitation program.';
  document.getElementById('lf-btn').className = `lf-btn ${isAdm ? 'adm-btn' : ''}`;
  document.getElementById('lc-hint').textContent = isAdm ? 'Admin credentials required.' : 'Your data is encrypted & HIPAA compliant 🔒';
  document.getElementById('demo-creds').style.display = isAdm ? 'none' : 'block';
  document.getElementById('lf-err').style.display = 'none';
}

function doLogin(){
  const email = document.getElementById('lf-email').value.trim().toLowerCase();
  const pass = document.getElementById('lf-pass').value;
  const err = document.getElementById('lf-err');
  err.style.display = 'none';
  
  if(!email || !pass){
    err.textContent = 'Please enter email and password.';
    err.style.display = 'block';
    return;
  }

  if(loginRole === 'admin'){
    const adm = qOne('SELECT * FROM admin_users WHERE LOWER(email)=? AND password=?', [email, pass]);
    if(!adm){
      err.textContent = 'Invalid admin credentials. Check email and password.';
      err.style.display = 'block';
      return;
    }
    currentRole = 'admin';
    currentUser = adm;
    hideSplash();
    showAdminApp();
    log(`Admin login: <strong>${adm.name}</strong>`, '#3fb950');
    toast(`Welcome, ${adm.name}!`, 'success');
  } else {
    const u = qOne('SELECT * FROM users WHERE LOWER(email)=? AND password=?', [email, pass]);
    if(!u || u.role !== 'patient'){
      err.textContent = 'Invalid patient credentials. Check your email & password.';
      err.style.display = 'block';
      return;
    }
    const pat = qOne('SELECT * FROM patients WHERE id=?', [u.patient_id]);
    if(!pat){
      err.textContent = 'Patient record not found. Please contact your clinic.';
      err.style.display = 'block';
      return;
    }
    currentRole = 'patient';
    currentUser = pat;
    hideSplash();
    showPatientApp(pat);
    log(`Patient login: <strong>${pat.first_name} ${pat.last_name}</strong>`, '#16a34a');
    toast(`Welcome back, ${pat.first_name}!`, 'success');
  }
}

document.addEventListener('DOMContentLoaded', () => {
  const ep = document.getElementById('lf-pass');
  const ee = document.getElementById('lf-email');
  if(ep) ep.addEventListener('keydown', e => { if(e.key === 'Enter') doLogin(); });
  if(ee) ee.addEventListener('keydown', e => { if(e.key === 'Enter') ep.focus(); });
});

function hideSplash(){
  document.getElementById('splash').classList.add('hide');
  setTimeout(() => document.getElementById('splash').style.display = 'none', 500);
}

function doLogout(){
  currentRole = null;
  currentUser = null;
  chatInited = false;
  aiIdx = 0;
  goalChartInst = null;
  Object.keys(CHARTS).forEach(k => { try{ CHARTS[k].destroy(); } catch(e){} });
  CHARTS = {};
  document.getElementById('pat-app').style.display = 'none';
  document.getElementById('adm-app').style.display = 'none';
  const sp = document.getElementById('splash');
  sp.classList.remove('hide');
  sp.style.display = 'flex';
  document.getElementById('lf-email').value = '';
  document.getElementById('lf-pass').value = '';
  document.getElementById('lf-err').style.display = 'none';
  patGoTo('home');
  admGoTo('dashboard', null);
  toast('Signed out successfully', 'info');
}

// ═══════════ PATIENT APP ═══════════
function showPatientApp(pat){
  const app = document.getElementById('pat-app');
  app.style.display = 'flex';
  app.style.flexDirection = 'column';
  app.style.height = '100%';
  exState = {};
  qAll('SELECT id FROM exercises WHERE active=1').forEach((ex, i) => {
    exState[ex.id] = i < 3 ? 'done' : i === 3 ? 'active' : 'todo';
  });
  renderPatientHome(pat);
  renderPatientExercises();
  renderGoals(pat);
  renderPatientAppts(pat);
  renderProfile(pat);
  renderNotifications(pat);
  renderPatientMessages(pat);
  if(!chatInited) initChat(pat);
}

function patGoTo(screen){
  document.querySelectorAll('.p-screen').forEach(s => s.classList.remove('active'));
  document.querySelectorAll('.p-nav-btn').forEach(b => b.classList.remove('active'));
  const sc = document.getElementById(`ps-${screen}`);
  if(sc) sc.classList.add('active');
  const nb = document.getElementById(`pnav-${screen}`);
  if(nb) nb.classList.add('active');
}

function renderPatientHome(pat){
  const h = new Date().getHours();
  document.getElementById('h-greet').textContent = h < 12 ? 'Good Morning ☀️' : h < 17 ? 'Good Afternoon 🌤️' : 'Good Evening 🌙';
  document.getElementById('h-name').textContent = `${pat.first_name} ${pat.last_name}`;
  document.getElementById('h-sub').textContent = `${pat.injury_level} · ${pat.ais} · Week ${pat.week}`;
  document.getElementById('h-status').textContent = `${pat.status} Rehabilitation`;
  document.getElementById('h-ring-pct').textContent = `${pat.recovery_pct}%`;
  const ring = document.getElementById('h-ring');
  if(ring){
    const circumference = 2 * Math.PI * 28;
    ring.style.strokeDashoffset = circumference * (1 - pat.recovery_pct / 100);
  }
  document.getElementById('pat-ava').textContent = pat.first_name[0] + pat.last_name[0];
  
  const ec = qOne('SELECT * FROM emergency_contacts WHERE patient_id=?', [pat.id]);
  document.getElementById('emg-sub').textContent = ec ? `${ec.name} · ${ec.phone}` : 'Tap to call 911';
  
  renderPatientMeds(pat);
  renderExChips();
  renderWater();
  
  const msgs = qAll('SELECT * FROM patient_messages WHERE patient_id=? AND read_by_patient=0 ORDER BY created_at DESC', [pat.id]);
  const notifCard = document.getElementById('home-notif-card');
  const appts = qAll('SELECT * FROM appointments WHERE patient_id=? AND date>=? ORDER BY date LIMIT 1', [pat.id, new Date().toISOString().split('T')[0]]);
  let notifHtml = '';
  if(msgs.length){
    notifHtml += `<div class="nitem"><div class="ndot" style="background:var(--blue);"></div><div class="ntxt">💬 <strong>${msgs[0].sender_name}</strong>: ${msgs[0].body.substring(0,60)}${msgs[0].body.length > 60 ? '…' : ''}</div><div class="ntime">Unread</div></div>`;
  }
  if(appts.length){
    const d = new Date(appts[0].date);
    notifHtml += `<div class="nitem"><div class="ndot" style="background:var(--amber);"></div><div class="ntxt">📅 Upcoming: <strong>${appts[0].type}</strong> on ${d.toLocaleDateString('en-US', {month:'short', day:'numeric'})} at ${appts[0].time}</div><div class="ntime">Scheduled</div></div>`;
  }
  notifHtml += `<div class="nitem"><div class="ndot" style="background:var(--green);"></div><div class="ntxt">🏆 Keep up your streak! ${Object.values(exState).filter(s => s === 'done').length} exercises done today.</div><div class="ntime">Today</div></div>`;
  notifCard.innerHTML = notifHtml || '<div style="color:var(--muted);font-size:12px;padding:8px 0;">No new notifications.</div>';

  const unreadMsgs = qAll('SELECT COUNT(*) as n FROM patient_messages WHERE patient_id=? AND read_by_patient=0', [pat.id]);
  const unreadCount = unreadMsgs[0]?.n || 0;
  document.getElementById('msg-dot').style.display = unreadCount > 0 ? 'block' : 'none';
}

function renderPatientMeds(pat){
  const meds = qAll('SELECT * FROM medications WHERE patient_id=? AND status="Active" ORDER BY name', [pat.id]);
  document.getElementById('med-list').innerHTML = meds.length ? meds.map(m => {
    const taken = m.taken_today === 1;
    return `<div class="meditem"><div class="medico" style="background:${taken ? 'var(--blue-s)' : 'var(--amber-s)'};">💊</div><div><div class="medname">${m.name}</div><div class="meddose">${m.frequency} · ${m.purpose}</div></div><button class="medchip" style="background:${taken ? 'var(--green-s)' : 'var(--amber-s)'};color:${taken ? 'var(--green)' : 'var(--amber)'};" onclick="toggleMed(${m.id},this,${taken})">${taken ? '✓ Taken' : '⏰ Take'}</button></div>`;
  }).join('') : '<div style="color:var(--muted);font-size:12px;padding:8px 0;">No active medications on record.</div>';
}

function toggleMed(id, el, isTaken){
  const newVal = isTaken ? 0 : 1;
  run('UPDATE medications SET taken_today=? WHERE id=?', [newVal, id]);
  const taken = newVal === 1;
  el.style.background = taken ? 'var(--green-s)' : 'var(--amber-s)';
  el.style.color = taken ? 'var(--green)' : 'var(--amber)';
  el.textContent = taken ? '✓ Taken' : '⏰ Take';
  el.setAttribute('onclick', `toggleMed(${id},this,${taken})`);
  toast(taken ? '💊 Medication marked as taken!' : '💊 Medication unmarked', 'info');
  log(`Medication ${taken ? 'taken' : 'unmarked'}: ID ${id}`, '#8b949e');
}

function renderExChips(){
  const allEx = qAll('SELECT * FROM exercises WHERE active=1');
  const doneCnt = Object.values(exState).filter(s => s === 'done').length;
  const totCnt = allEx.length;
  document.getElementById('h-ex-badge').textContent = `${doneCnt}/${totCnt} →`;
  document.getElementById('ex-done-cnt').textContent = doneCnt;
  document.getElementById('ex-tot-cnt').textContent = totCnt;
  document.getElementById('h-ex-chips').innerHTML = allEx.slice(0,8).map(ex => {
    const done = exState[ex.id] === 'done';
    return `<div onclick="openVidModal(${ex.id})" style="flex-shrink:0;background:${done ? '#dcfce7' : 'var(--blue-s)'};border:1.5px solid ${done ? '#86efac' : '#93c5fd'};border-radius:13px;padding:10px 11px;cursor:pointer;text-align:center;min-width:78px;"> <div style="font-size:20px;margin-bottom:3px;">${ex.emoji || '💪'}</div> <div style="font-size:10px;font-weight:700;color:${done ? 'var(--green)' : 'var(--blue)'};max-width:68px;overflow:hidden;text-overflow:ellipsis;white-space:nowrap;">${ex.name.split('—')[0].trim()}</div> <div style="font-size:9px;color:var(--muted);margin-top:1px;">${done ? '✓ Done' : ex.duration + 'm'}</div> </div>`;
  }).join('') || '<div style="color:var(--muted);font-size:12px;padding:10px;">No exercises added yet. Ask your admin to add exercises.</div>';
}

function renderWater(){
  const g = document.getElementById('water-grid');
  if(!g) return;
  g.innerHTML = Array.from({length:8}, (_, i) => 
    `<div class="wg ${i < waterCount ? 'filled' : ''}" onclick="toggleWater(${i})">💧</div>`
  ).join('');
  document.getElementById('water-lbl').textContent = `${waterCount}/8`;
}

function toggleWater(i){
  waterCount = i < waterCount ? i : i + 1;
  renderWater();
  if(waterCount === 8) toast('🎉 Daily water goal reached!', 'success');
  else toast(`💧 ${waterCount}/8 glasses logged`, 'info');
}

function setPain(l, btn){
  document.querySelectorAll('.pb').forEach(b => b.classList.remove('sel'));
  btn.classList.add('sel');
  const lbs = ['None', 'Minimal', 'Mild', 'Moderate', 'Severe', 'Maximum'];
  document.getElementById('pain-label').textContent = `Level ${l} — ${lbs[l]}`;
  if(l >= 4) toast('⚠️ High pain detected. Contact your therapist.', 'warn');
  else toast(`Pain level ${l} logged ✓`, 'info');
  log(`Patient pain logged: ${l}/5`, '#f85149');
}

function setMood(e, btn){
  document.querySelectorAll('.mbtn').forEach(b => b.classList.remove('sel'));
  btn.classList.add('sel');
  const moods = {'😊':'Happy', '😐':'Neutral', '😔':'Feeling down', '😤':'Frustrated', '💪':'Motivated'};
  toast(`Mood: ${moods[e] || e}`, 'info');
  log(`Patient mood: ${e}`, '#8b949e');
}

// ═══════════ EXERCISES ═══════════
function setExLevel(level, el){
  currentExLevel = level;
  document.querySelectorAll('.ltab').forEach(t => t.classList.remove('active'));
  el.classList.add('active');
  renderPatientExercises();
}

function renderPatientExercises(){
  const allEx = qAll('SELECT * FROM exercises WHERE active=1 ORDER BY difficulty,name');
  const filtered = currentExLevel === 'All' ? allEx : allEx.filter(e => e.difficulty === currentExLevel);
  
  ['Beginner', 'Intermediate', 'Advanced'].forEach(l => {
    const el = document.getElementById(`cnt-${l[0]}`);
    if(el) el.textContent = allEx.filter(e => e.difficulty === l).length;
  });
  
  const doneCnt = Object.values(exState).filter(s => s === 'done').length;
  document.getElementById('ex-done-cnt').textContent = doneCnt;
  document.getElementById('ex-tot-cnt').textContent = allEx.length;
  
  const content = document.getElementById('ex-scroll');
  if(!content) return;
  
  if(!filtered.length){
    content.innerHTML = '<div style="text-align:center;padding:50px 20px;color:var(--muted);font-size:14px;">No exercises at this level.<br><span style="font-size:12px;opacity:0.7;">Your admin can add exercises from the clinical dashboard.</span></div>';
    return;
  }
  
  const c = LEVEL_COLORS[currentExLevel] || LEVEL_COLORS.Beginner;
  content.innerHTML = filtered.map(ex => {
    const done = exState[ex.id] === 'done';
    const active = exState[ex.id] === 'active';
    const thumb = THUMBS[ex.category] || THUMBS['Upper Limb'];
    const pct = done ? 100 : active ? 45 : 0;
    return `<div class="vcard ${done ? 'done' : ''}" onclick="openVidModal(${ex.id})"> 
      <div class="vthumb">
        <img class="vthumb-img" src="${thumb}" alt="${ex.name}" loading="lazy" onerror="this.style.display='none'"> 
        <div class="vcat-badge">${ex.category}</div>
        <div class="vdur-badge">▶ ${ex.duration}:00</div>
        ${done ? '<div class="vdone-badge">✓ Done</div>' : ''} 
        <div class="vplay-wrap"><div class="play-circle"><div class="play-tri"></div></div></div> 
      </div> 
      <div class="vinfo"> 
        <div class="vname">${ex.emoji || '💪'} ${ex.name}</div> 
        <div class="vmeta">${ex.target ? ex.target.split(',')[0] : '—'}</div> 
        <div class="vrow"> 
          <span class="etag" style="background:${LEVEL_COLORS[ex.difficulty]?.bg || c.bg};color:${LEVEL_COLORS[ex.difficulty]?.text || c.text};">${ex.difficulty}</span> 
          <span class="etag" style="background:#f1f5f9;color:#64748b;">${ex.duration} min</span> 
          <button class="vsbtn" style="background:${done ? 'var(--green)' : 'var(--blue)'};" onclick="event.stopPropagation();openVidModal(${ex.id})">${done ? '✓ Done' : '▶ Start'}</button> 
        </div> 
        <div class="vprog"><div class="vprog-fill" style="background:${LEVEL_COLORS[ex.difficulty]?.text || c.text};width:${pct}%;"></div></div> 
      </div> 
    </div>`;
  }).join('');
}

function openVidModal(id){
  currentExId = id;
  const ex = qOne('SELECT * FROM exercises WHERE id=?', [id]);
  if(!ex) return;
  document.getElementById('vmp-name').textContent = ex.name;
  document.getElementById('vmp-cat').textContent = ex.category;
  document.getElementById('vm-title').textContent = `${ex.emoji || '💪'} ${ex.name}`;
  const c = LEVEL_COLORS[ex.difficulty] || LEVEL_COLORS.Beginner;
  document.getElementById('vm-tags').innerHTML = 
    `<span class="etag" style="background:${c.bg};color:${c.text};">${ex.difficulty}</span>` +
    `<span class="etag" style="background:var(--blue-s);color:var(--blue);">${ex.category}</span>` +
    `<span class="etag" style="background:#f1f5f9;color:#64748b;">${ex.duration} min</span>`;
  document.getElementById('vm-instr').textContent = ex.instructions || 'Follow your therapist\'s instructions for this exercise.';
  document.getElementById('reps-num').textContent = `3 × ${currentReps}`;
  
  clearInterval(timerInt);
  timerRunning = false;
  timerSecs = 0;
  document.getElementById('tnum').textContent = '00:00';
  document.getElementById('vmpov').style.display = 'flex';
  document.getElementById('timer-view').style.display = 'none';
  document.getElementById('vmodal-bg').classList.add('open');
  log(`Opened exercise: ${ex.name}`, '#2f81f7');
}

function closeVidModal(e){
  if(e.target.id === 'vmodal-bg') closeVidModalDirect();
}

function closeVidModalDirect(){
  document.getElementById('vmodal-bg').classList.remove('open');
  clearInterval(timerInt);
  timerRunning = false;
}

function startTimer(){
  document.getElementById('vmpov').style.display = 'none';
  document.getElementById('timer-view').style.display = 'flex';
  timerSecs = 0;
  timerRunning = true;
  timerInt = setInterval(() => {
    if(timerRunning){
      timerSecs++;
      const m = Math.floor(timerSecs / 60);
      const s = timerSecs % 60;
      document.getElementById('tnum').textContent = `${String(m).padStart(2,'0')}:${String(s).padStart(2,'0')}`;
    }
  }, 1000);
}

function toggleTimer(){
  if(timerRunning){
    timerRunning = false;
    document.getElementById('t-play-btn').textContent = '▶';
  } else {
    timerRunning = true;
    document.getElementById('t-play-btn').textContent = '⏸';
  }
}

function resetTimer(){
  clearInterval(timerInt);
  timerRunning = false;
  timerSecs = 0;
  document.getElementById('tnum').textContent = '00:00';
  document.getElementById('t-play-btn').textContent = '▶';
}

function adjustReps(d){
  currentReps = Math.max(1, Math.min(30, currentReps + d));
  document.getElementById('reps-num').textContent = `3 × ${currentReps}`;
}

function completeExercise(){
  if(!currentExId) return;
  exState[currentExId] = 'done';
  closeVidModalDirect();
  renderPatientExercises();
  renderExChips();
  const ex = qOne('SELECT * FROM exercises WHERE id=?', [currentExId]);
  toast(`✅ "${ex?.name || 'Exercise'}" completed! Great work!`, 'success');
  log(`Exercise completed: ${ex?.name || 'ID ' + currentExId}`, '#3fb950');
}

// ═══════════ GOALS ═══════════
function renderGoals(pat){
  const days = ['M', 'T', 'W', 'T', 'F', 'S', 'S'];
  const streaks = [1,1,1,1,0,1,1];
  document.getElementById('streak-grid').innerHTML = days.map((d,i) => 
    `<div class="sday"><div class="scircle" style="background:${streaks[i] ? 'var(--navy)' : '#e2e8f0'};color:${streaks[i] ? '#fff' : 'var(--muted)'};">${streaks[i] ? '🔥' : d}</div><span class="slbl">${d}</span></div>`
  ).join('');

  const domains = [
    ['Upper Limb 💪', pat.upper_limb, '#2563eb'],
    ['Trunk Stability ⚖️', pat.trunk, '#0d9488'],
    ['Fine Motor ✋', pat.fine_motor, '#7c3aed'],
    ['Sensory 🧠', pat.sensory, '#d97706']
  ];
  
  document.getElementById('prog-card').innerHTML = domains.map(([n, v, c]) => 
    `<div class="prog-row"><div class="prog-lr"><span class="prog-n">${n}</span><span class="prog-p" style="color:${c};">${v}%</span></div><div class="prog-track"><div class="prog-fill" style="width:${v}%;background:${c};"></div></div></div>`
  ).join('');

  const milestones = [
    ['First independent transfer', pat.week > 2, 'Week 3'],
    ['10 min sitting balance', pat.week > 1, 'Week 2'],
    ['Wheelchair propulsion 100m', pat.week > 4, 'Week 5'],
    ['ASIA assessment completed', pat.week > 1, 'Week 2'],
    ['Pain score < 3 for 7 days', pat.recovery_pct > 50, 'Week 8'],
    ['Complete exercise program', pat.week > 6, 'Week 7'],
    ['Independent dressing upper body', pat.week > 10, 'Week 11'],
  ];
  
  const achieved = milestones.filter(m => m[1]).length;
  document.getElementById('ms-count').textContent = `${achieved} of ${milestones.length} achieved`;
  document.getElementById('ms-list').innerHTML = milestones.map(([n, done, wk]) => 
    `<div class="msitem"><div class="mschk ${done ? 'ms-done' : 'ms-todo'}">${done ? '✓' : '○'}</div><div><div class="msname">${n}</div><div class="mswk">${done ? 'Achieved' : 'Target: ' + wk}</div></div></div>`
  ).join('');

  const wks = ['Wk1', 'Wk2', 'Wk4', 'Wk6', 'Wk8', 'Wk10', 'Wk12', 'Wk' + pat.week];
  const recData = [20, 28, 35, 42, 50, 58, 65, pat.recovery_pct];
  const ctx = document.getElementById('goal-chart');
  if(!ctx) return;
  
  if(goalChartInst) goalChartInst.destroy();
  goalChartInst = new Chart(ctx, {
    type: 'line',
    data: {
      labels: wks,
      datasets: [{
        label: 'Recovery %',
        data: recData,
        borderColor: '#2563eb',
        backgroundColor: 'rgba(37,99,235,0.1)',
        tension: 0.4,
        fill: true,
        pointBackgroundColor: '#2563eb',
        pointRadius: 3
      }]
    },
    options: {
      responsive: true,
      maintainAspectRatio: false,
      plugins: { legend: { display: false } },
      scales: {
        y: { min: 0, max: 100, grid: { color: 'rgba(0,0,0,0.05)' }, ticks: { font: { size: 10 } } },
        x: { grid: { display: false }, ticks: { font: { size: 10 } } }
      }
    }
  });
}

// ═══════════ APPOINTMENTS ═══════════
function renderPatientAppts(pat){
  const appts = qAll('SELECT * FROM appointments WHERE patient_id=? ORDER BY date,time', [pat.id]);
  const upcoming = appts.filter(a => a.date >= new Date().toISOString().split('T')[0]);
  const badge = document.getElementById('appt-badge');
  if(badge){
    badge.textContent = upcoming.length;
    badge.style.display = upcoming.length > 0 ? 'flex' : 'none';
  }
  
  const modeColors = {
    'In-Person': 'background:var(--blue-s);color:var(--blue)',
    'Telehealth': 'background:var(--teal-s);color:var(--teal)',
    'Home Visit': 'background:var(--green-s);color:var(--green)'
  };
  
  document.getElementById('appt-list').innerHTML = upcoming.length ? upcoming.map(a => {
    const d = new Date(a.date);
    const mc = modeColors[a.mode] || 'background:var(--bg);color:var(--muted)';
    return `<div class="acard"><div class="adate"><div class="amonth">${d.toLocaleDateString('en-US', {month:'short'})}</div><div class="aday">${d.getDate()}</div></div><div><div class="aname">${a.type}</div><div class="asub">${a.time} · ${a.therapist}</div></div><div class="amode" style="${mc};">${a.mode}</div></div>`;
  }).join('') : '<div style="text-align:center;padding:30px;color:var(--muted);font-size:13px;">No upcoming appointments.<br><span style="font-size:11px;">Your care team will schedule sessions from the admin panel.</span></div>';

  const therapists = [...new Set(qAll('SELECT DISTINCT therapist FROM appointments WHERE patient_id=?', [pat.id]).map(r => r.therapist))];
  if(pat.therapist && !therapists.includes(pat.therapist)) therapists.unshift(pat.therapist);
  const tColors = ['#2563eb', '#0d9488', '#7c3aed', '#d97706'];
  
  document.getElementById('care-team').innerHTML = therapists.slice(0,4).map((t, i) => 
    `<div class="ctitem"><div class="ctava" style="background:${tColors[i % 4]};">${t.split(' ').map(w => w[0]).slice(0,2).join('')}</div><div><div class="ctname">${t}</div><div class="ctrole">Care Team Member</div></div><button class="ctcall" onclick="toast('Calling care team member','info')">📞 Call</button></div>`
  ).join('') || '<div style="color:var(--muted);font-size:12px;padding:8px 0;">No care team on record.</div>';
}

// ═══════════ PROFILE ═══════════
function renderProfile(pat){
  document.getElementById('prof-ava').textContent = pat.first_name[0] + pat.last_name[0];
  document.getElementById('prof-ava').style.background = pat.status === 'Critical' ? 'var(--red)' : '#2563eb';
  document.getElementById('prof-name').textContent = `${pat.first_name} ${pat.last_name}`;
  document.getElementById('prof-sub').textContent = `${pat.injury_level} · ${pat.ais} · ${pat.program}`;
  const dob = new Date(pat.dob);
  const age = Math.floor((Date.now() - dob) / (365.25 * 24 * 60 * 60 * 1000));
  
  document.getElementById('prof-info').innerHTML = 
    `<div class="meditem"><div class="medico" style="background:var(--blue-s);">👤</div><div><div class="medname">Personal</div><div class="meddose">${pat.gender} · ${age} years · DOB ${pat.dob}</div></div></div>` +
    `<div class="meditem"><div class="medico" style="background:var(--amber-s);">📞</div><div><div class="medname">Contact</div><div class="meddose">${pat.phone || 'N/A'} · ${pat.email}</div></div></div>` +
    `<div class="meditem"><div class="medico" style="background:var(--purple-s);">🧠</div><div><div class="medname">Injury</div><div class="meddose">${pat.injury_level} ${pat.ais} · Week ${pat.week}</div></div></div>` +
    `<div class="meditem"><div class="medico" style="background:var(--green-s);">💪</div><div><div class="medname">Recovery</div><div class="meddose">${pat.recovery_pct}% overall · ${pat.program}</div></div></div>` +
    `<div class="meditem" style="border-bottom:none;"><div class="medico" style="background:var(--teal-s);">👨‍⚕️</div><div><div class="medname">Therapist</div><div class="meddose">${pat.therapist}</div></div></div>`;
}

function changePassword(){
  const cur = document.getElementById('pw-current').value;
  const nw = document.getElementById('pw-new').value;
  const con = document.getElementById('pw-confirm').value;
  if(!cur || !nw || !con){ toast('Fill in all password fields', 'warn'); return; }
  
  const u = qOne('SELECT * FROM users WHERE patient_id=? AND password=?', [currentUser.id, cur]);
  if(!u){ toast('Current password is incorrect', 'error'); return; }
  if(nw !== con){ toast('New passwords do not match', 'error'); return; }
  if(nw.length < 6){ toast('Password must be at least 6 characters', 'warn'); return; }
  
  run('UPDATE users SET password=? WHERE patient_id=?', [nw, currentUser.id]);
  document.getElementById('pw-current').value = '';
  document.getElementById('pw-new').value = '';
  document.getElementById('pw-confirm').value = '';
  toast('✅ Password updated successfully!', 'success');
  log(`Patient password changed: ${currentUser.first_name} ${currentUser.last_name}`, '#3fb950');
}

// ═══════════ MESSAGES ═══════════
function renderPatientMessages(pat){
  const msgs = qAll('SELECT * FROM patient_messages WHERE patient_id=? ORDER BY created_at DESC', [pat.id]);
  const container = document.getElementById('messages-list');
  if(!container) return;
  
  if(!msgs.length){
    container.innerHTML = '<div style="color:var(--muted);font-size:13px;text-align:center;padding:30px;">No messages from your care team yet.</div>';
    return;
  }
  
  run('UPDATE patient_messages SET read_by_patient=1 WHERE patient_id=?', [pat.id]);
  document.getElementById('msg-dot').style.display = 'none';
  
  container.innerHTML = msgs.map(m => {
    const d = new Date(m.created_at);
    const catColors = {
      'General': 'var(--blue)',
      'Appointment': 'var(--amber)',
      'Exercise Update': 'var(--green)',
      'Medication': 'var(--purple)',
      'Alert': 'var(--red)'
    };
    return `<div class="msg-item ${m.read_by_patient ? '' : 'msg-unread'}"> 
      <div style="display:flex;justify-content:space-between;align-items:center;margin-bottom:5px;"> 
        <div class="msg-from">👨‍⚕️ ${m.sender_name}</div> 
        <span style="font-size:10px;padding:2px 8px;border-radius:5px;background:var(--blue-s);color:var(--blue);font-weight:700;">${m.category}</span> 
      </div> 
      <div class="msg-preview">${m.body}</div> 
      <div class="msg-time" style="margin-top:5px;">${d.toLocaleDateString()} ${d.toLocaleTimeString([], {hour:'2-digit', minute:'2-digit'})}</div> 
    </div>`;
  }).join('');
}

// ═══════════ NOTIFICATIONS ═══════════
function renderNotifications(pat){
  const notifs = qAll('SELECT * FROM notifications WHERE patient_id=? ORDER BY created_at DESC', [pat.id]);
  const today = new Date().toLocaleDateString();
  const todayNotifs = notifs.filter(n => new Date(n.created_at).toLocaleDateString() === today);
  const olderNotifs = notifs.filter(n => new Date(n.created_at).toLocaleDateString() !== today);
  const typeColors = {info:'var(--blue)', success:'var(--green)', warn:'var(--amber)', error:'var(--red)'};
  
  function renderList(list){
    return list.length ? list.map(n => 
      `<div class="nitem"><div class="ndot" style="background:${typeColors[n.type] || 'var(--blue)'}"></div><div class="ntxt">${n.message}</div><div class="ntime">${new Date(n.created_at).toLocaleTimeString([],{hour:'2-digit', minute:'2-digit'})}</div></div>`
    ).join('') : '<div style="color:var(--muted);font-size:12px;padding:8px 0;">No notifications.</div>';
  }
  
  document.getElementById('notif-list-today').innerHTML = renderList(todayNotifs);
  document.getElementById('notif-list-yest').innerHTML = renderList(olderNotifs);
}

function clearNotifs(){
  if(currentUser) run('UPDATE notifications SET read=1 WHERE patient_id=?', [currentUser.id]);
  toast('All notifications cleared', 'info');
  renderNotifications(currentUser);
}

// ═══════════ AI CHAT ═══════════
const AI_RESPONSES = [
  p => `Based on your profile, ${p.first_name}, your recovery is at ${p.recovery_pct}% — you're doing ${p.recovery_pct > 60 ? 'excellent' : 'solid'} work! Your ${p.injury_level} ${p.ais} classification means we focus on ${p.injury_level.startsWith('C') ? 'upper limb function and respiratory health' : 'trunk stability and lower limb activation'}.`,
  p => `For today, I recommend starting with your ${p.injury_level.startsWith('C') ? 'Shoulder Depression pressure relief push-ups (every 30 min!)' : 'Seated Trunk Balance exercises'}. These are foundational for your level. Aim for 3 sets, listening carefully to your body.`,
  () => 'Spasticity management: Regular stretching (hold 60s), proper positioning, temperature modulation (warm baths help), and consistent exercise. Baclofen timing matters — take it 30min before exercise. Discuss your spasticity patterns with your therapist.',
  () => 'Pain management for SCI: Distinguish neuropathic from musculoskeletal pain. Neuropathic (burning/electric) responds to gabapentin; musculoskeletal to positioning and ice/heat. Track pain 0-10 daily. Anything ≥7 warrants immediate contact with your care team.',
  p => `Your ${p.program} schedule means consistency is key. Even on tough days, try at least your pressure relief exercises and breathing exercises — these are non-negotiable for SCI health.`,
  () => 'Hydration reminder: For SCI patients, adequate hydration supports bladder function and skin integrity. Your goal is 8 glasses daily. The water tracker is your best friend!',
];

function initChat(pat){
  chatInited = true;
  const msgs = document.getElementById('chat-msgs');
  if(!msgs) return;
  addAIMessage(`Hi ${pat.first_name}! 👋 I'm your NeuroPath AI assistant, specialized in SCI rehabilitation. I have access to your recovery data — ${pat.recovery_pct}% overall recovery at Week ${pat.week}. Ask me anything about your rehab, exercises, or SCI management!`);
}

function addAIMessage(text){
  const msgs = document.getElementById('chat-msgs');
  if(!msgs) return;
  const div = document.createElement('div');
  div.className = 'chat-row';
  div.innerHTML = `<div class="chat-ava" style="background:var(--navy);">🧠</div><div class="bubble ai">${text}</div>`;
  msgs.appendChild(div);
  scrollChat();
}

function addUserMessage(text){
  const msgs = document.getElementById('chat-msgs');
  if(!msgs) return;
  const div = document.createElement('div');
  div.className = 'chat-row me';
  div.innerHTML = `<div class="bubble me">${text}</div><div class="chat-ava" style="background:var(--blue);">👤</div>`;
  msgs.appendChild(div);
  scrollChat();
}

function addTyping(){
  const msgs = document.getElementById('chat-msgs');
  if(!msgs) return;
  const div = document.createElement('div');
  div.className = 'chat-row';
  div.id = 'typing-ind';
  div.innerHTML = `<div class="chat-ava" style="background:var(--navy);">🧠</div><div class="t-bub"><div class="tdot"></div><div class="tdot"></div><div class="tdot"></div></div>`;
  msgs.appendChild(div);
  scrollChat();
}

function scrollChat(){
  const sc = document.getElementById('chat-scroll');
  if(sc) sc.scrollTop = sc.scrollHeight;
}

function injectChat(text){
  document.getElementById('chat-inp').value = text;
  sendChat();
}

function sendChat(){
  const inp = document.getElementById('chat-inp');
  if(!inp) return;
  const text = inp.value.trim();
  if(!text) return;
  
  inp.value = '';
  inp.style.height = 'auto';
  addUserMessage(text);
  addTyping();
  
  setTimeout(() => {
    const typing = document.getElementById('typing-ind');
    if(typing) typing.remove();
    const response = AI_RESPONSES[aiIdx % AI_RESPONSES.length](currentUser || {first_name:'Patient', recovery_pct:50, injury_level:'T1', ais:'AIS D', program:'Rehab', week:1});
    aiIdx++;
    addAIMessage(response);
    log(`AI chat interaction: "${text.substring(0,30)}…"`, '#8b949e');
  }, 1400 + Math.random() * 600);
}

function callEmergency(){
  const ec = currentUser ? qOne('SELECT * FROM emergency_contacts WHERE patient_id=?', [currentUser.id]) : null;
  if(ec){
    toast(`📞 Calling ${ec.name} — ${ec.phone}`, 'warn');
    log(`Emergency contact called: ${ec.name}`, '#f85149');
  } else {
    toast('📞 Calling emergency services (911)', 'error');
  }
}

function callTherapist(){
  toast(`📞 Calling ${currentUser?.therapist || 'your therapist'}…`, 'info');
}

function downloadReport(){
  if(!currentUser) return;
  const text = `NeuroPath Recovery Report\n${'='.repeat(40)}\nPatient: ${currentUser.first_name} ${currentUser.last_name}\nInjury: ${currentUser.injury_level} ${currentUser.ais}\nWeek: ${currentUser.week}\nRecovery: ${currentUser.recovery_pct}%\nProgram: ${currentUser.program}\nTherapist: ${currentUser.therapist}\n\nDomain Progress:\nUpper Limb: ${currentUser.upper_limb}%\nTrunk: ${currentUser.trunk}%\nFine Motor: ${currentUser.fine_motor}%\nSensory: ${currentUser.sensory}%\n\nGenerated: ${new Date().toLocaleString()}`;
  const blob = new Blob([text], {type:'text/plain'});
  const url = URL.createObjectURL(blob);
  const a = document.createElement('a');
  a.href = url;
  a.download = `NeuroPath_Report_${currentUser.first_name}_${currentUser.last_name}.txt`;
  a.click();
  URL.revokeObjectURL(url);
  toast('📤 Recovery report downloaded!', 'success');
}

// ═══════════ ADMIN APP ═══════════
function showAdminApp(){
  const app = document.getElementById('adm-app');
  app.style.display = 'flex';
  app.style.flexDirection = 'column';
  app.style.height = '100%';
  document.getElementById('adm-user-label').textContent = `${currentUser.name} · ${currentUser.role}`;
  document.getElementById('dash-date').textContent = new Date().toLocaleDateString('en-US', {weekday:'long', year:'numeric', month:'long', day:'numeric'});
  renderDashboard();
  renderPatients();
  renderAdminExercises();
  renderAdminMeds();
  renderAdminAppts();
  renderEmergencies();
  renderProgress();
  renderAdminMsgs();
  populatePatientSelects();
}

function admGoTo(sec, el){
  document.querySelectorAll('.adm-sec').forEach(s => s.classList.remove('active'));
  document.querySelectorAll('.adm-snav-item').forEach(i => i.classList.remove('active'));
  const s = document.getElementById(`adm-${sec}`);
  if(s) s.classList.add('active');
  if(el) el.classList.add('active');
  
  if(sec === 'exercises') renderAdminExercises();
  if(sec === 'medications') renderAdminMeds();
  if(sec === 'patients') renderPatients();
  if(sec === 'appointments') renderAdminAppts();
  if(sec === 'progress') renderProgress();
  if(sec === 'emergencies') renderEmergencies();
  if(sec === 'messaging') renderAdminMsgs();
  if(sec === 'dashboard') renderDashboard();
}

function renderDashboard(){
  const pts = qAll('SELECT * FROM patients');
  const active = pts.filter(p => p.status === 'Active').length;
  const critical = pts.filter(p => p.status === 'Critical').length;
  const avgRec = pts.length ? Math.round(pts.reduce((s, p) => s + p.recovery_pct, 0) / pts.length) : 0;
  
  document.getElementById('st-total').textContent = pts.length;
  document.getElementById('st-active').textContent = active;
  document.getElementById('st-rec').textContent = `${avgRec}%`;
  document.getElementById('st-crit').textContent = critical;
  document.getElementById('st-total-t').textContent = `${pts.length} enrolled`;
  document.getElementById('snav-pt').textContent = pts.length;
  document.getElementById('snav-crit').textContent = critical;
  
  const exs = qAll('SELECT COUNT(*) as n FROM exercises WHERE active=1');
  document.getElementById('snav-ex').textContent = exs[0]?.n || 0;
  const meds = qAll('SELECT COUNT(*) as n FROM medications WHERE status="Active"');
  document.getElementById('snav-med').textContent = meds[0]?.n || 0;

  document.getElementById('dash-pt-tbody').innerHTML = pts.slice(0,5).map(p => {
    const sc = p.status === 'Critical' ? 'at-red' : p.status === 'Active' ? 'at-green' : 'at-gray';
    return `<tr>
      <td><div class="tdprimary">${p.first_name} ${p.last_name}</div><div class="tdmono">${p.email}</div></td>
      <td><span class="atag at-blue">${p.injury_level}</span></td>
      <td><span class="tdmono">${p.ais}</span></td>
      <td>${p.week}</td>
      <td><div style="width:60px;"><div class="apbar"><div class="apbar-fill" style="width:${p.recovery_pct}%;background:${p.recovery_pct > 60 ? 'var(--adm-green)' : p.recovery_pct > 30 ? 'var(--adm-warn)' : 'var(--adm-red)'}"></div></div><div style="font-size:10px;color:var(--adm-muted);margin-top:2px;">${p.recovery_pct}%</div></div></td>
      <td><span class="atag ${sc}">${p.status}</span></td>
      <td><button class="abtn abtn-ghost abtn-sm" onclick="openPatientDetail(${p.id})">View</button></td>
    </tr>`;
  }).join('') || '<tr><td colspan="7" style="text-align:center;color:var(--adm-muted);padding:20px;">No patients registered.</td></tr>';

  const domainAvgs = ['Upper Limb', 'Trunk', 'Fine Motor', 'Sensory'].map((d, i) => {
    const keys = ['upper_limb', 'trunk', 'fine_motor', 'sensory'];
    const avg = pts.length ? Math.round(pts.reduce((s, p) => s + (p[keys[i]] || 0), 0) / pts.length) : 0;
    const colors = ['#2f81f7', '#39c5cf', '#7c3aed', '#d29922'];
    return `<div style="margin-bottom:10px;"><div style="display:flex;justify-content:space-between;font-size:11px;color:var(--adm-muted);margin-bottom:4px;"><span>${d}</span><span style="color:var(--adm-text);font-weight:700;">${avg}%</span></div><div class="adm-pbar"><div class="adm-pbar-fill" style="width:${avg}%;background:${colors[i]};"></div></div></div>`;
  });
  document.getElementById('motor-bars').innerHTML = domainAvgs.join('');

  setTimeout(() => {
    const recCtx = document.getElementById('ch-rec');
    if(recCtx){
      if(CHARTS.rec) CHARTS.rec.destroy();
      CHARTS.rec = new Chart(recCtx, {
        type: 'line',
        data: {
          labels: ['W1', 'W2', 'W4', 'W6', 'W8', 'W10', 'W12', 'W14'],
          datasets: [{
            label: 'Avg Recovery',
            data: [22, 28, 35, 42, 50, 56, 62, avgRec],
            borderColor: '#2f81f7',
            backgroundColor: 'rgba(47,129,247,0.1)',
            tension: 0.4,
            fill: true,
            pointRadius: 3
          }]
        },
        options: {
          responsive: true,
          maintainAspectRatio: false,
          plugins: { legend: { display: false } },
          scales: {
            y: { min: 0, max: 100, grid: { color: 'rgba(255,255,255,0.05)' }, ticks: { color: '#7d8590', font: { size: 10 } } },
            x: { grid: { display: false }, ticks: { color: '#7d8590', font: { size: 10 } } }
          }
        }
      });
    }
    
    const injCtx = document.getElementById('ch-inj');
    if(injCtx && pts.length){
      if(CHARTS.inj) CHARTS.inj.destroy();
      const injCounts = {};
      pts.forEach(p => { injCounts[p.injury_level] = (injCounts[p.injury_level] || 0) + 1; });
      CHARTS.inj = new Chart(injCtx, {
        type: 'doughnut',
        data: {
          labels: Object.keys(injCounts),
          datasets: [{
            data: Object.values(injCounts),
            backgroundColor: ['#2f81f7', '#3fb950', '#d29922', '#f85149', '#39c5cf', '#7c3aed'],
            borderWidth: 0
          }]
        },
        options: {
          responsive: true,
          maintainAspectRatio: false,
          plugins: {
            legend: {
              position: 'bottom',
              labels: { color: '#7d8590', font: { size: 10 }, boxWidth: 10 }
            }
          }
        }
      });
    }
  }, 100);
}

function renderPatients(search = ''){
  const statusFilter = document.getElementById('pt-filter-status')?.value || '';
  let pts = qAll('SELECT * FROM patients ORDER BY status DESC,last_name');
  
  if(search){
    const q = search.toLowerCase();
    pts = pts.filter(p => `${p.first_name} ${p.last_name} ${p.email} ${p.injury_level}`.toLowerCase().includes(q));
  }
  if(statusFilter) pts = pts.filter(p => p.status === statusFilter);
  
  document.getElementById('pt-count-lbl').textContent = `${pts.length} patient${pts.length !== 1 ? 's' : ''} found`;
  document.getElementById('pt-tbody').innerHTML = pts.map(p => {
    const dob = new Date(p.dob);
    const age = Math.floor((Date.now() - dob) / (365.25 * 24 * 60 * 60 * 1000));
    const sc = p.status === 'Critical' ? 'at-red' : p.status === 'Active' ? 'at-green' : 'at-gray';
    return `<tr>
      <td><div class="tdprimary">${p.first_name} ${p.last_name}</div><div class="tdmono">${p.email}</div></td>
      <td>${age} · ${p.gender[0]}</td>
      <td><span class="atag at-blue">${p.injury_level}</span></td>
      <td><span class="tdmono">${p.ais}</span></td>
      <td>${p.week}</td>
      <td><div class="apbar" style="width:60px;"><div class="apbar-fill" style="width:${p.recovery_pct}%;background:${p.recovery_pct > 60 ? 'var(--adm-green)' : p.recovery_pct > 30 ? 'var(--adm-warn)' : 'var(--adm-red)'}"></div></div><div style="font-size:10px;color:var(--adm-muted);margin-top:2px;">${p.recovery_pct}%</div></td>
      <td><span class="atag ${sc}">${p.status}</span></td>
      <td style="white-space:nowrap;"><button class="abtn abtn-ghost abtn-sm" onclick="openPatientDetail(${p.id})" style="margin-right:3px;">View</button><button class="abtn abtn-danger abtn-sm" onclick="deletePatient(${p.id})">Del</button></td>
    </tr>`;
  }).join('') || '<tr><td colspan="8" style="text-align:center;color:var(--adm-muted);padding:20px;">No patients found.</td></tr>';
}

function savePatient(){
  const first = document.getElementById('f-first').value.trim();
  const last = document.getElementById('f-last').value.trim();
  const dob = document.getElementById('f-dob').value;
  const loginEmail = document.getElementById('f-login-email').value.trim().toLowerCase();
  const loginPass = document.getElementById('f-login-pass').value;
  
  if(!first || !last || !dob){ toast('First name, last name & DOB required', 'warn'); return; }
  if(!loginEmail || !loginPass){ toast('Login email & password required', 'warn'); return; }
  if(qOne('SELECT id FROM users WHERE email=?', [loginEmail])){ toast('Email already in use', 'error'); return; }

  run('INSERT INTO patients(first_name,last_name,dob,gender,phone,email,injury_level,ais,therapist,program,notes,status,recovery_pct,upper_limb,trunk,fine_motor,sensory,week,created_at) VALUES(?,?,?,?,?,?,?,?,?,?,?,?,?,?,?,?,?,?,?)',
    [first, last, dob, 
     document.getElementById('f-gender').value,
     document.getElementById('f-phone').value,
     document.getElementById('f-email').value,
     document.getElementById('f-injury').value,
     document.getElementById('f-ais').value,
     document.getElementById('f-therapist').value,
     document.getElementById('f-program').value,
     document.getElementById('f-notes').value,
     'Active',
     parseInt(document.getElementById('f-rec').value) || 25,
     25, 20, 15, 10, 1,
     new Date().toISOString()]);
  
  const pid = lastId();
  run('INSERT INTO users(email,password,role,patient_id) VALUES(?,?,?,?)', [loginEmail, loginPass, 'patient', pid]);
  
  const ecName = document.getElementById('f-ec-name').value;
  const ecPhone = document.getElementById('f-ec-phone').value;
  if(ecName && ecPhone){
    run('INSERT INTO emergency_contacts(patient_id,name,phone,relationship) VALUES(?,?,?,?)',
      [pid, ecName, ecPhone, document.getElementById('f-ec-rel').value]);
  }
  
  run('INSERT INTO notifications(patient_id,type,message,created_at) VALUES(?,?,?,?)',
    [pid, 'info', `Welcome to NeuroPath, ${first}! Your rehabilitation program has been set up.`, new Date().toISOString()]);

  toast(`✅ Patient ${first} ${last} registered! Login: ${loginEmail}`, 'success');
  log(`New patient registered: <strong>${first} ${last}</strong> (ID: ${pid})`, '#3fb950');
  
  populatePatientSelects();
  renderDashboard();
  
  ['f-first','f-last','f-dob','f-phone','f-email','f-notes','f-ec-name','f-ec-phone','f-ec-rel','f-login-email'].forEach(id => {
    const el = document.getElementById(id);
    if(el) el.value = '';
  });
  document.getElementById('f-login-pass').value = 'rehab1234';
  admGoTo('patients', null);
}

function deletePatient(id){
  if(!confirm('Delete this patient? This removes all their data.')) return;
  const p = qOne('SELECT * FROM patients WHERE id=?', [id]);
  run('DELETE FROM patients WHERE id=?', [id]);
  run('DELETE FROM users WHERE patient_id=?', [id]);
  run('DELETE FROM appointments WHERE patient_id=?', [id]);
  run('DELETE FROM medications WHERE patient_id=?', [id]);
  run('DELETE FROM emergency_contacts WHERE patient_id=?', [id]);
  run('DELETE FROM patient_messages WHERE patient_id=?', [id]);
  run('DELETE FROM notifications WHERE patient_id=?', [id]);
  toast(`Patient ${p?.first_name} ${p?.last_name} deleted`, 'warn');
  log(`Patient deleted: <strong>${p?.first_name} ${p?.last_name}</strong>`, '#f85149');
  renderPatients();
  renderDashboard();
  populatePatientSelects();
}

function openPatientDetail(id){
  const p = qOne('SELECT * FROM patients WHERE id=?', [id]);
  if(!p) return;
  
  const ec = qOne('SELECT * FROM emergency_contacts WHERE patient_id=?', [id]);
  const meds = qAll('SELECT * FROM medications WHERE patient_id=?', [id]);
  const appts = qAll('SELECT * FROM appointments WHERE patient_id=? ORDER BY date', [id]);
  const dob = new Date(p.dob);
  const age = Math.floor((Date.now() - dob) / (365.25 * 24 * 60 * 60 * 1000));
  
  document.getElementById('mpd-title').textContent = `${p.first_name} ${p.last_name}`;
  document.getElementById('mpd-body').innerHTML = 
    `<div style="display:grid;grid-template-columns:1fr 1fr;gap:12px;margin-bottom:16px;">
      <div style="background:var(--adm-card);border:1px solid var(--adm-border2);border-radius:8px;padding:12px;">
        <div style="font-size:10px;color:var(--adm-muted);margin-bottom:6px;text-transform:uppercase;font-weight:700;">Patient Info</div>
        <div style="font-size:12px;color:var(--adm-text);line-height:1.8;">${age} years · ${p.gender}<br>${p.injury_level} ${p.ais}<br>Week ${p.week} of rehabilitation<br>${p.program}</div>
      </div>
      <div style="background:var(--adm-card);border:1px solid var(--adm-border2);border-radius:8px;padding:12px;">
        <div style="font-size:10px;color:var(--adm-muted);margin-bottom:6px;text-transform:uppercase;font-weight:700;">Recovery</div>
        <div style="font-size:28px;font-weight:800;color:var(--adm-blue);">${p.recovery_pct}%</div>
        <div style="font-size:11px;color:var(--adm-muted);">Upper: ${p.upper_limb}% · Trunk: ${p.trunk}%<br>Fine Motor: ${p.fine_motor}% · Sensory: ${p.sensory}%</div>
        <div style="margin-top:8px;"><label style="font-size:10px;color:var(--adm-muted);">Update Recovery %</label><div style="display:flex;gap:6px;margin-top:4px;"><input type="number" id="edit-rec-input" value="${p.recovery_pct}" min="0" max="100" style="width:70px;padding:4px 8px;background:var(--adm-surf);border:1px solid var(--adm-border);border-radius:4px;color:var(--adm-text);font-size:12px;"><button class="abtn abtn-primary abtn-sm" onclick="updateRecovery(${p.id})">Update</button></div></div>
      </div>
    </div>
    <div style="margin-bottom:12px;"><div style="font-size:10px;color:var(--adm-muted);margin-bottom:6px;text-transform:uppercase;font-weight:700;">Clinical Notes</div><div style="font-size:12px;color:var(--adm-muted);line-height:1.5;background:var(--adm-card);border:1px solid var(--adm-border2);border-radius:6px;padding:10px;">${p.notes || 'No notes.'}</div></div>
    ${ec ? `<div style="margin-bottom:12px;"><div style="font-size:10px;color:var(--adm-muted);margin-bottom:6px;text-transform:uppercase;font-weight:700;">Emergency Contact</div><div style="font-size:12px;color:var(--adm-text);">${ec.name} · ${ec.phone} · ${ec.relationship}</div></div>` : ''}
    <div style="margin-bottom:12px;"><div style="font-size:10px;color:var(--adm-muted);margin-bottom:6px;text-transform:uppercase;font-weight:700;">Active Medications (${meds.length})</div><div style="font-size:12px;color:var(--adm-muted);">${meds.length ? meds.map(m => `${m.name} ${m.dose} · ${m.frequency}`).join('<br>') : 'None prescribed.'}</div></div>
    <div><div style="font-size:10px;color:var(--adm-muted);margin-bottom:6px;text-transform:uppercase;font-weight:700;">Appointments (${appts.length})</div><div style="font-size:12px;color:var(--adm-muted);">${appts.length ? appts.map(a => `${a.date} ${a.time} — ${a.type} (${a.mode})`).join('<br>') : 'None scheduled.'}</div></div>`;
  
  document.getElementById('mpd-del-btn').onclick = () => {
    closeAdmModal('modal-pt-detail');
    deletePatient(id);
  };
  
  openAdmModal('modal-pt-detail');
}

function updateRecovery(patId){
  const newVal = parseInt(document.getElementById('edit-rec-input').value);
  if(isNaN(newVal) || newVal < 0 || newVal > 100){ toast('Recovery % must be 0-100', 'warn'); return; }
  
  run('UPDATE patients SET recovery_pct=? WHERE id=?', [newVal, patId]);
  run('INSERT INTO notifications(patient_id,type,message,created_at) VALUES(?,?,?,?)',
    [patId, 'info', `Your care team has updated your recovery progress to ${newVal}%.`, new Date().toISOString()]);
  
  toast(`Recovery updated to ${newVal}%`, 'success');
  log(`Recovery updated for patient ID ${patId}: ${newVal}%`, '#3fb950');
  renderDashboard();
  closeAdmModal('modal-pt-detail');
}

// ═══════════ EXERCISES ADMIN ═══════════
function renderAdminExercises(){
  const exs = qAll('SELECT * FROM exercises ORDER BY difficulty,category,name');
  document.getElementById('snav-ex').textContent = exs.filter(e => e.active).length;
  
  document.getElementById('ex-tbody').innerHTML = exs.map(ex => 
    `<tr>
      <td><div class="tdprimary">${ex.emoji || '💪'} ${ex.name}</div><div class="tdmono">${ex.target || '—'}</div></td>
      <td><span class="atag at-blue">${ex.category}</span></td>
      <td><span class="atag" style="${ex.difficulty === 'Beginner' ? 'background:rgba(63,185,80,.1);color:#3fb950;border:1px solid rgba(63,185,80,.2)' : ex.difficulty === 'Intermediate' ? 'background:rgba(210,153,34,.1);color:#d29922;border:1px solid rgba(210,153,34,.2)' : 'background:rgba(248,81,73,.1);color:#f85149;border:1px solid rgba(248,81,73,.2)'}">${ex.difficulty}</span></td>
      <td>${ex.duration} min</td>
      <td style="max-width:150px;overflow:hidden;text-overflow:ellipsis;white-space:nowrap;">${ex.target || '—'}</td>
      <td><span class="atag ${ex.active ? 'at-green' : 'at-gray'}">${ex.active ? 'Active' : 'Hidden'}</span></td>
      <td style="white-space:nowrap;"><button class="abtn abtn-ghost abtn-sm" onclick="editExercise(${ex.id})" style="margin-right:3px;">Edit</button><button class="abtn abtn-${ex.active ? 'danger' : 'primary'} abtn-sm" onclick="toggleExercise(${ex.id},${ex.active})">${ex.active ? 'Hide' : 'Show'}</button></td>
    </tr>`
  ).join('') || '<tr><td colspan="7" style="text-align:center;color:var(--adm-muted);padding:20px;">No exercises. Add your first exercise!</td></tr>';
}

function openExModal(){
  document.getElementById('ex-edit-id').value = '';
  document.getElementById('modal-ex-title').textContent = 'Add Exercise';
  ['ex-name','ex-target','ex-instr'].forEach(id => document.getElementById(id).value = '');
  document.getElementById('ex-emoji').value = '💪';
  document.getElementById('ex-dur').value = '10';
  document.getElementById('ex-active').checked = true;
  openAdmModal('modal-ex');
}

function editExercise(id){
  const ex = qOne('SELECT * FROM exercises WHERE id=?', [id]);
  if(!ex) return;
  document.getElementById('ex-edit-id').value = id;
  document.getElementById('modal-ex-title').textContent = 'Edit Exercise';
  document.getElementById('ex-name').value = ex.name;
  document.getElementById('ex-cat').value = ex.category;
  document.getElementById('ex-diff').value = ex.difficulty;
  document.getElementById('ex-dur').value = ex.duration;
  document.getElementById('ex-target').value = ex.target || '';
  document.getElementById('ex-instr').value = ex.instructions || '';
  document.getElementById('ex-emoji').value = ex.emoji || '💪';
  document.getElementById('ex-active').checked = !!ex.active;
  openAdmModal('modal-ex');
}

function saveExercise(){
  const name = document.getElementById('ex-name').value.trim();
  const instr = document.getElementById('ex-instr').value.trim();
  if(!name){ toast('Exercise name required', 'warn'); return; }
  
  const editId = document.getElementById('ex-edit-id').value;
  const data = [
    name,
    document.getElementById('ex-cat').value,
    document.getElementById('ex-diff').value,
    parseInt(document.getElementById('ex-dur').value) || 10,
    document.getElementById('ex-target').value,
    instr,
    document.getElementById('ex-emoji').value,
    document.getElementById('ex-active').checked ? 1 : 0
  ];
  
  if(editId){
    run('UPDATE exercises SET name=?,category=?,difficulty=?,duration=?,target=?,instructions=?,emoji=?,active=? WHERE id=?', [...data, editId]);
    toast('✅ Exercise updated! Patient app synced.', 'success');
    log(`Exercise updated: <strong>${name}</strong>`, '#2f81f7');
  } else {
    run('INSERT INTO exercises(name,category,difficulty,duration,target,instructions,emoji,active,created_at) VALUES(?,?,?,?,?,?,?,?,?)', [...data, new Date().toISOString()]);
    toast('✅ Exercise added! Now visible to patients.', 'success');
    log(`New exercise added: <strong>${name}</strong>`, '#3fb950');
  }
  
  closeAdmModal('modal-ex');
  renderAdminExercises();
}

function toggleExercise(id, current){
  run('UPDATE exercises SET active=? WHERE id=?', [current ? 0 : 1, id]);
  toast(current ? 'Exercise hidden from patients' : 'Exercise now visible to patients', 'info');
  renderAdminExercises();
  if(currentRole === 'patient'){
    exState = {};
    qAll('SELECT id FROM exercises WHERE active=1').forEach((ex, i) => {
      exState[ex.id] = exState[ex.id] || 'todo';
    });
    renderPatientExercises();
  }
}

// ═══════════ MEDICATIONS ADMIN ═══════════
function renderAdminMeds(){
  const patFilter = document.getElementById('med-filter-patient')?.value || '';
  const statusFilter = document.getElementById('med-filter-status')?.value || '';
  let meds = qAll('SELECT m.*,p.first_name,p.last_name FROM medications m JOIN patients p ON m.patient_id=p.id ORDER BY p.last_name,m.name');
  
  if(patFilter) meds = meds.filter(m => m.patient_id == patFilter);
  if(statusFilter) meds = meds.filter(m => m.status === statusFilter);
  
  document.getElementById('snav-med').textContent = meds.filter(m => m.status === 'Active').length;
  document.getElementById('med-tbody').innerHTML = meds.map(m => 
    `<tr>
      <td><div class="tdprimary">${m.first_name} ${m.last_name}</div></td>
      <td><div class="tdprimary">💊 ${m.name}</div></td>
      <td class="tdmono">${m.dose}</td>
      <td>${m.frequency}</td>
      <td style="max-width:130px;overflow:hidden;text-overflow:ellipsis;white-space:nowrap;">${m.purpose}</td>
      <td><span class="atag ${m.status === 'Active' ? 'at-green' : 'at-gray'}">${m.status}</span></td>
      <td style="white-space:nowrap;"><button class="abtn abtn-ghost abtn-sm" onclick="editMed(${m.id})" style="margin-right:3px;">Edit</button><button class="abtn abtn-danger abtn-sm" onclick="deleteMed(${m.id})">Del</button></td>
    </tr>`
  ).join('') || '<tr><td colspan="7" style="text-align:center;color:var(--adm-muted);padding:20px;">No medications found.</td></tr>';
}

function openMedModal(){
  document.getElementById('med-edit-id').value = '';
  document.getElementById('modal-med-title').textContent = 'Prescribe Medication';
  ['med-name','med-dose','med-purpose'].forEach(id => document.getElementById(id).value = '');
  openAdmModal('modal-med');
}

function editMed(id){
  const m = qOne('SELECT * FROM medications WHERE id=?', [id]);
  if(!m) return;
  document.getElementById('med-edit-id').value = id;
  document.getElementById('modal-med-title').textContent = 'Edit Medication';
  document.getElementById('med-patient').value = m.patient_id;
  document.getElementById('med-name').value = m.name;
  document.getElementById('med-dose').value = m.dose;
  document.getElementById('med-freq').value = m.frequency;
  document.getElementById('med-purpose').value = m.purpose || '';
  document.getElementById('med-status').value = m.status;
  openAdmModal('modal-med');
}

function saveMedication(){
  const patId = document.getElementById('med-patient').value;
  const name = document.getElementById('med-name').value.trim();
  if(!patId || !name){ toast('Patient and medication name required', 'warn'); return; }
  
  const editId = document.getElementById('med-edit-id').value;
  const data = [
    patId,
    name,
    document.getElementById('med-dose').value,
    document.getElementById('med-freq').value,
    document.getElementById('med-purpose').value,
    document.getElementById('med-status').value
  ];
  
  if(editId){
    run('UPDATE medications SET patient_id=?,name=?,dose=?,frequency=?,purpose=?,status=? WHERE id=?', [...data, editId]);
    toast('✅ Medication updated!', 'success');
  } else {
    run('INSERT INTO medications(patient_id,name,dose,frequency,purpose,status) VALUES(?,?,?,?,?,?)', data);
    run('INSERT INTO notifications(patient_id,type,message,created_at) VALUES(?,?,?,?)',
      [patId, 'info', `New medication prescribed: ${name}. Check your medication list.`, new Date().toISOString()]);
    toast('✅ Medication prescribed! Patient notified.', 'success');
    log(`Medication prescribed: <strong>${name}</strong> to patient ID ${patId}`, '#3fb950');
  }
  
  closeAdmModal('modal-med');
  renderAdminMeds();
}

function deleteMed(id){
  if(!confirm('Delete this medication?')) return;
  run('DELETE FROM medications WHERE id=?', [id]);
  toast('Medication removed', 'warn');
  renderAdminMeds();
}

// ═══════════ APPOINTMENTS ADMIN ═══════════
function renderAdminAppts(){
  const appts = qAll('SELECT a.*,p.first_name,p.last_name FROM appointments a JOIN patients p ON a.patient_id=p.id ORDER BY a.date,a.time');
  const modeColors = {'In-Person':'at-blue', 'Telehealth':'at-teal', 'Home Visit':'at-green'};
  const statusColors = {'Scheduled':'at-blue', 'Completed':'at-green', 'Cancelled':'at-red'};
  
  document.getElementById('appt-tbody').innerHTML = appts.map(a => 
    `<tr>
      <td><div class="tdprimary">${a.first_name} ${a.last_name}</div></td>
      <td>${a.type}</td>
      <td class="tdmono">${a.date}</td>
      <td class="tdmono">${a.time}</td>
      <td>${a.therapist}</td>
      <td><span class="atag ${modeColors[a.mode] || 'at-gray'}">${a.mode}</span></td>
      <td><span class="atag ${statusColors[a.status] || 'at-gray'}">${a.status}</span></td>
      <td style="white-space:nowrap;"><button class="abtn abtn-ghost abtn-sm" onclick="completeAppt(${a.id})" style="margin-right:3px;">✓</button><button class="abtn abtn-danger abtn-sm" onclick="deleteAppt(${a.id})">Del</button></td>
    </tr>`
  ).join('') || '<tr><td colspan="8" style="text-align:center;color:var(--adm-muted);padding:20px;">No appointments.</td></tr>';
}

function openApptModal(){
  document.getElementById('appt-date').valueAsDate = new Date();
  openAdmModal('modal-appt');
}

function saveAppt(){
  const patId = document.getElementById('appt-pat').value;
  const date = document.getElementById('appt-date').value;
  const time = document.getElementById('appt-time').value;
  
  if(!patId || !date || !time){ toast('Patient, date & time required', 'warn'); return; }
  
  run('INSERT INTO appointments(patient_id,type,date,time,therapist,mode,status) VALUES(?,?,?,?,?,?,"Scheduled")',
    [patId,
     document.getElementById('appt-type').value,
     date,
     time,
     document.getElementById('appt-ther').value,
     document.getElementById('appt-mode').value]);
  
  const p = qOne('SELECT first_name,last_name FROM patients WHERE id=?', [patId]);
  
  run('INSERT INTO notifications(patient_id,type,message,created_at) VALUES(?,?,?,?)',
    [patId, 'info', `New appointment scheduled: ${document.getElementById('appt-type').value} on ${date} at ${time}.`, new Date().toISOString()]);
  
  run('INSERT INTO patient_messages(patient_id,from_admin,sender_name,category,body,read_by_patient,created_at) VALUES(?,1,?,?,?,0,?)',
    [patId, currentUser?.name || 'Admin', 'Appointment',
     `Your ${document.getElementById('appt-type').value} appointment has been scheduled for ${date} at ${time} with ${document.getElementById('appt-ther').value}.`,
     new Date().toISOString()]);
  
  toast(`✅ Appointment scheduled for ${p?.first_name} ${p?.last_name}`, 'success');
  log(`Appointment scheduled: ${document.getElementById('appt-type').value} for patient ${patId} on ${date}`, '#3fb950');
  
  closeAdmModal('modal-appt');
  renderAdminAppts();
}

function completeAppt(id){
  run('UPDATE appointments SET status="Completed" WHERE id=?', [id]);
  toast('Appointment marked complete', 'success');
  renderAdminAppts();
}

function deleteAppt(id){
  if(!confirm('Cancel this appointment?')) return;
  run('DELETE FROM appointments WHERE id=?', [id]);
  toast('Appointment cancelled', 'warn');
  renderAdminAppts();
}

// ═══════════ PROGRESS ADMIN ═══════════
function renderProgress(){
  const pts = qAll('SELECT * FROM patients ORDER BY status,last_name');
  document.getElementById('prog-tbody').innerHTML = pts.map(p => {
    const trend = p.recovery_pct > 60 ? '↑' : '→';
    const trendColor = p.recovery_pct > 60 ? 'var(--adm-green)' : 'var(--adm-warn)';
    return `<tr>
      <td><div class="tdprimary">${p.first_name} ${p.last_name}</div></td>
      <td><span class="atag at-blue">${p.injury_level}</span></td>
      <td>${p.week}</td>
      <td>${p.upper_limb}%</td>
      <td>${p.trunk}%</td>
      <td>${p.fine_motor}%</td>
      <td>${p.sensory}%</td>
      <td><strong style="color:${p.recovery_pct > 60 ? 'var(--adm-green)' : 'var(--adm-warn)'};">${p.recovery_pct}%</strong></td>
      <td><button class="abtn abtn-ghost abtn-sm" onclick="openPatientDetail(${p.id})">Edit</button></td>
    </tr>`;
  }).join('') || '<tr><td colspan="9" style="text-align:center;color:var(--adm-muted);padding:20px;">No patients.</td></tr>';
}

// ═══════════ EMERGENCY ═══════════
function renderEmergencies(){
  const pts = qAll('SELECT p.*,ec.name as ec_name,ec.phone as ec_phone,ec.relationship FROM patients p LEFT JOIN emergency_contacts ec ON p.id=ec.patient_id ORDER BY p.status DESC');
  const sc = {'Active':'at-green', 'Critical':'at-red', 'Discharged':'at-gray'};
  
  document.getElementById('emg-tbody').innerHTML = pts.map(p => 
    `<tr>
      <td><div class="tdprimary">${p.first_name} ${p.last_name}</div></td>
      <td><span class="atag ${sc[p.status] || 'at-gray'}">${p.status}</span></td>
      <td><span class="atag at-blue">${p.injury_level}</span></td>
      <td>${p.ec_name || '—'}</td>
      <td class="tdmono">${p.ec_phone || '—'}</td>
      <td>${p.relationship || '—'}</td>
      <td><button class="abtn abtn-primary abtn-sm" onclick="toast('Calling emergency contact','warn')">📞 Call</button></td>
    </tr>`
  ).join('') || '<tr><td colspan="7" style="text-align:center;color:var(--adm-muted);padding:20px;">No emergency contacts on file.</td></tr>';
}

// ═══════════ MESSAGING ADMIN ═══════════
function renderAdminMsgs(){
  const msgs = qAll('SELECT m.*,p.first_name,p.last_name FROM patient_messages m JOIN patients p ON m.patient_id=p.id ORDER BY m.created_at DESC LIMIT 20');
  document.getElementById('admin-msg-list').innerHTML = msgs.length ? msgs.map(m => 
    `<div class="msg-thread">
      <div class="msg-thread-name">To: ${m.first_name} ${m.last_name} <span class="atag at-blue" style="font-size:9px;">${m.category}</span></div>
      <div class="msg-thread-msg">${m.body}</div>
      <div style="font-size:10px;color:var(--adm-muted);margin-top:5px;">${new Date(m.created_at).toLocaleString()} · ${m.read_by_patient ? 'Read' : 'Unread'}</div>
    </div>`
  ).join('') : '<div style="color:var(--adm-muted);font-size:12px;text-align:center;padding:20px;">No messages sent yet.</div>';
}

function sendAdminMessage(){
  const patId = document.getElementById('msg-to-patient').value;
  const body = document.getElementById('msg-body').value.trim();
  const cat = document.getElementById('msg-category').value;
  
  if(!patId || !body){ toast('Select a patient and write a message', 'warn'); return; }
  
  run('INSERT INTO patient_messages(patient_id,from_admin,sender_name,category,body,read_by_patient,created_at) VALUES(?,1,?,?,?,0,?)',
    [patId, currentUser?.name || 'Admin', cat, body, new Date().toISOString()]);
  
  run('INSERT INTO notifications(patient_id,type,message,created_at) VALUES(?,?,?,?)',
    [patId, 'info', `New message from ${currentUser?.name || 'your care team'}: ${body.substring(0,60)}…`, new Date().toISOString()]);
  
  const p = qOne('SELECT first_name,last_name FROM patients WHERE id=?', [patId]);
  toast(`✅ Message sent to ${p?.first_name} ${p?.last_name}!`, 'success');
  log(`Message sent to patient ${patId}: "${body.substring(0,40)}…"`, '#3fb950');
  
  document.getElementById('msg-body').value = '';
  renderAdminMsgs();
}

// ═══════════ HELPERS ═══════════
function populatePatientSelects(){
  const pts = qAll('SELECT id,first_name,last_name FROM patients ORDER BY last_name');
  const opts = pts.map(p => `<option value="${p.id}">${p.first_name} ${p.last_name}</option>`).join('');
  
  ['appt-pat', 'msg-to-patient', 'med-patient'].forEach(id => {
    const el = document.getElementById(id);
    if(el) el.innerHTML = opts;
  });
  
  const mfp = document.getElementById('med-filter-patient');
  if(mfp) mfp.innerHTML = '<option value="">All Patients</option>' + opts;
}

function openAdmModal(id){
  document.getElementById(id).classList.add('open');
}

function closeAdmModal(id){
  document.getElementById(id).classList.remove('open');
}

function exportCSV(){
  const pts = qAll('SELECT * FROM patients');
  if(!pts.length){ toast('No patient data to export', 'warn'); return; }
  
  const headers = 'ID,First Name,Last Name,DOB,Gender,Injury,AIS,Status,Recovery%,Week,Therapist,Program\n';
  const rows = pts.map(p => 
    `${p.id},${p.first_name},${p.last_name},${p.dob},${p.gender},${p.injury_level},${p.ais},${p.status},${p.recovery_pct},${p.week},"${p.therapist}","${p.program}"`
  ).join('\n');
  
  const blob = new Blob([headers + rows], {type:'text/csv'});
  const url = URL.createObjectURL(blob);
  const a = document.createElement('a');
  a.href = url;
  a.download = `NeuroPath_Patients_${new Date().toISOString().split('T')[0]}.csv`;
  a.click();
  URL.revokeObjectURL(url);
  toast('📊 CSV exported', 'success');
  log('CSV export', '#8b949e');
}

// ═══════════ BOOT ═══════════
(async () => {
  try {
    await initDB();
    log('NeuroPath v2 initialized — database ready', '#3fb950');
    console.log('DB init complete');
  } catch(e) {
    console.error('DB init failed:', e);
    const errEl = document.getElementById('lf-err');
    if(errEl){
      errEl.textContent = 'Database initialization failed. Please refresh.';
      errEl.style.display = 'block';
    }
  }
})();
</script>
</body>
</html>

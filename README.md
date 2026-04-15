<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1.0,maximum-scale=1.0">
<title>Piloto — Customer App</title>
<link href="https://fonts.googleapis.com/css2?family=Playfair+Display:wght@700;900&family=DM+Sans:wght@300;400;500&display=swap" rel="stylesheet">
<style>
:root{
  --blue:#1B6FEA;
  --navy:#0A1628;
  --green:#00C896;
  --sky:#E8F0FE;
  --white:#F7F9FC;
  --gray:#6B7280;
  --light:#E5E7EB;
  --red:#FF4757;
  --amber:#F59E0B;
  --card:#fff;
  --bg:#F7F9FC;
}
*{margin:0;padding:0;box-sizing:border-box;-webkit-tap-highlight-color:transparent}
html,body{height:100%;font-family:'DM Sans',sans-serif;background:#e8edf5;display:flex;align-items:center;justify-content:center}
/* DEVICE SHELL */
.device{width:390px;height:844px;background:var(--navy);border-radius:50px;padding:12px;box-shadow:0 40px 80px rgba(0,0,0,.35),0 0 0 1px rgba(255,255,255,.06);position:relative;overflow:hidden}
.device-inner{width:100%;height:100%;background:var(--bg);border-radius:40px;overflow:hidden;position:relative;display:flex;flex-direction:column}
/* STATUS BAR */
.status-bar{height:44px;display:flex;align-items:center;justify-content:space-between;padding:0 28px;background:inherit;flex-shrink:0;position:relative;z-index:50}
.sb-time{font-size:15px;font-weight:500;color:var(--navy)}
.sb-icons{display:flex;align-items:center;gap:6px;font-size:12px;color:var(--navy)}
.notch{position:absolute;top:0;left:50%;transform:translateX(-50%);width:120px;height:34px;background:var(--navy);border-radius:0 0 20px 20px;z-index:100}
/* SCREENS */
.screen{position:absolute;inset:0;top:44px;bottom:80px;overflow-y:auto;overflow-x:hidden;opacity:0;pointer-events:none;transition:opacity .25s ease,transform .25s ease;transform:translateX(30px);background:var(--bg)}
.screen.active{opacity:1;pointer-events:all;transform:translateX(0)}
.screen.prev{transform:translateX(-30px)}
.screen::-webkit-scrollbar{display:none}
/* BOTTOM NAV */
.bottom-nav{height:80px;background:#fff;border-top:1px solid #eef0f5;display:flex;align-items:flex-start;padding-top:8px;flex-shrink:0;position:relative;z-index:50}
.bn-item{flex:1;display:flex;flex-direction:column;align-items:center;gap:3px;cursor:pointer;padding:4px 0;border:none;background:transparent}
.bn-icon{width:24px;height:24px;display:flex;align-items:center;justify-content:center;transition:transform .15s}
.bn-label{font-size:10px;color:#bbb;letter-spacing:.02em;font-family:'DM Sans',sans-serif}
.bn-item.on .bn-label{color:var(--blue)}
.bn-item:active .bn-icon{transform:scale(.85)}
.bn-indicator{width:4px;height:4px;background:var(--blue);border-radius:50%;opacity:0;transition:opacity .2s}
.bn-item.on .bn-indicator{opacity:1}

/* ===== SCREEN 1: HOME ===== */
.home-header{background:var(--navy);padding:20px 24px 28px;position:relative;overflow:hidden}
.hh-grid{position:absolute;inset:0;background-image:linear-gradient(rgba(27,111,234,.08) 1px,transparent 1px),linear-gradient(90deg,rgba(27,111,234,.08) 1px,transparent 1px);background-size:36px 36px}
.hh-content{position:relative;z-index:2}
.hh-top{display:flex;align-items:center;justify-content:space-between;margin-bottom:16px}
.hh-greeting{font-size:12px;color:rgba(255,255,255,.45);letter-spacing:.04em}
.hh-name{font-size:20px;font-weight:500;color:#fff;font-family:'Playfair Display',serif}
.hh-avatar{width:40px;height:40px;background:var(--blue);border-radius:50%;display:flex;align-items:center;justify-content:center;font-size:15px;font-weight:700;color:#fff;font-family:'Playfair Display',serif;border:2px solid rgba(255,255,255,.2)}
.hh-loc{display:inline-flex;align-items:center;gap:6px;background:rgba(255,255,255,.1);border:1px solid rgba(255,255,255,.15);border-radius:100px;padding:6px 14px;margin-bottom:20px}
.hh-loc-dot{width:7px;height:7px;background:var(--green);border-radius:50%;animation:blink 2s infinite}
@keyframes blink{0%,100%{opacity:1}50%{opacity:.4}}
.hh-loc span{font-size:12px;color:rgba(255,255,255,.75)}
.search-wrap{background:#fff;border-radius:16px;padding:14px 16px;display:flex;align-items:center;gap:12px;box-shadow:0 8px 24px rgba(0,0,0,.15)}
.search-icon{width:36px;height:36px;background:var(--blue);border-radius:10px;display:flex;align-items:center;justify-content:center;flex-shrink:0}
.search-input{font-size:14px;color:#bbb;flex:1;font-family:'DM Sans',sans-serif;cursor:pointer}
.search-filter{width:32px;height:32px;background:var(--sky);border-radius:8px;display:flex;align-items:center;justify-content:center;flex-shrink:0}
.quick-pills{display:flex;gap:8px;padding:16px 20px 4px;overflow-x:auto}
.quick-pills::-webkit-scrollbar{display:none}
.qp{background:#fff;border:1.5px solid var(--light);border-radius:100px;padding:8px 16px;font-size:12px;font-weight:500;color:var(--gray);white-space:nowrap;flex-shrink:0;cursor:pointer;transition:all .2s}
.qp.on{background:var(--blue);color:#fff;border-color:var(--blue)}
.section-title-row{display:flex;align-items:center;justify-content:space-between;padding:16px 20px 10px}
.st-label{font-size:14px;font-weight:500;color:var(--navy)}
.st-link{font-size:12px;color:var(--blue)}
/* Driver cards */
.driver-list{padding:0 16px 8px;display:flex;flex-direction:column;gap:8px}
.dcard{background:#fff;border:1px solid #eef0f5;border-radius:18px;padding:14px 16px;display:flex;align-items:center;gap:14px;cursor:pointer;transition:all .2s;box-shadow:0 2px 8px rgba(0,0,0,.04)}
.dcard:active{transform:scale(.98);box-shadow:none}
.dc-av{width:48px;height:48px;border-radius:50%;display:flex;align-items:center;justify-content:center;font-family:'Playfair Display',serif;font-size:18px;font-weight:700;color:#fff;flex-shrink:0;position:relative}
.dc-online{position:absolute;bottom:1px;right:1px;width:12px;height:12px;background:var(--green);border-radius:50%;border:2px solid #fff}
.dc-info{flex:1}
.dc-name{font-size:15px;font-weight:500;color:var(--navy)}
.dc-meta{font-size:12px;color:var(--gray);margin-top:2px;display:flex;align-items:center;gap:6px}
.dc-verified{background:#EAF3DE;color:#27500A;font-size:10px;font-weight:500;padding:2px 7px;border-radius:100px}
.dc-right{text-align:right}
.dc-eta{font-size:16px;font-weight:500;color:var(--navy)}
.dc-eta-lbl{font-size:10px;color:var(--gray);margin-top:1px}
.dc-rate{font-size:11px;color:var(--amber);margin-top:3px}
/* Services strip */
.services-strip{padding:8px 16px 16px}
.svc-row{display:grid;grid-template-columns:repeat(4,1fr);gap:8px}
.svc-item{background:#fff;border-radius:14px;padding:12px 8px;text-align:center;cursor:pointer;transition:all .2s;border:1.5px solid transparent}
.svc-item:active{transform:scale(.95)}
.svc-item.featured{border-color:var(--blue);background:var(--sky)}
.svc-icon-wrap{width:36px;height:36px;border-radius:10px;display:flex;align-items:center;justify-content:center;margin:0 auto 7px}
.svc-name{font-size:11px;font-weight:500;color:var(--navy)}
.svc-price{font-size:10px;color:var(--gray);margin-top:2px}

/* ===== SCREEN 2: BOOKING ===== */
.booking-map{height:220px;background:#dde6f0;position:relative;overflow:hidden}
.bm-grid{position:absolute;inset:0;background:repeating-linear-gradient(0deg,rgba(27,111,234,.05) 0,rgba(27,111,234,.05) 1px,transparent 1px,transparent 40px),repeating-linear-gradient(90deg,rgba(27,111,234,.05) 0,rgba(27,111,234,.05) 1px,transparent 1px,transparent 40px)}
.bm-road-h{position:absolute;top:45%;left:0;right:0;height:18px;background:rgba(255,255,255,.9);transform:translateY(-50%)}
.bm-road-h2{position:absolute;top:72%;left:0;right:0;height:10px;background:rgba(255,255,255,.7);transform:translateY(-50%)}
.bm-road-v{position:absolute;left:38%;top:0;bottom:0;width:14px;background:rgba(255,255,255,.9)}
.bm-road-v2{position:absolute;left:68%;top:0;bottom:0;width:8px;background:rgba(255,255,255,.7)}
.bm-pin-from{position:absolute;top:28%;left:34%;transform:translate(-50%,-100%)}
.bm-pin-to{position:absolute;top:62%;left:65%;transform:translate(-50%,-100%)}
.pin-dot{width:14px;height:14px;border-radius:50%;border:3px solid #fff;box-shadow:0 2px 8px rgba(0,0,0,.2)}
.pin-label{font-size:9px;font-weight:500;background:#fff;border-radius:4px;padding:2px 5px;margin-top:2px;text-align:center;box-shadow:0 1px 4px rgba(0,0,0,.12);color:var(--navy)}
.bm-car{position:absolute;top:42%;left:48%;font-size:18px;animation:carMove 3s ease-in-out infinite alternate}
@keyframes carMove{from{left:44%;top:44%}to{left:52%;top:40%}}
.bm-route{position:absolute;top:35%;left:38%;width:28%;height:18%;border:2px dashed rgba(27,111,234,.5);border-right:none;border-bottom:none;border-radius:8px 0 0 0}
.bm-back-btn{position:absolute;top:12px;left:12px;width:36px;height:36px;background:#fff;border-radius:50%;display:flex;align-items:center;justify-content:center;cursor:pointer;box-shadow:0 2px 8px rgba(0,0,0,.12)}
.booking-sheet{background:#fff;border-radius:24px 24px 0 0;margin-top:-20px;padding:8px 20px 20px;position:relative}
.sheet-handle{width:36px;height:4px;background:#e5e9f0;border-radius:2px;margin:0 auto 18px}
.booking-sheet-title{font-size:16px;font-weight:500;color:var(--navy);margin-bottom:14px;font-family:'Playfair Display',serif}
.loc-row{display:flex;align-items:flex-start;gap:12px;margin-bottom:8px}
.loc-dot-wrap{display:flex;flex-direction:column;align-items:center;gap:0;padding-top:4px}
.loc-dot{width:10px;height:10px;border-radius:50%;flex-shrink:0}
.loc-line{width:2px;flex:1;min-height:20px;background:#e5e9f0;margin:3px 0}
.loc-text{flex:1}
.loc-main{font-size:14px;font-weight:500;color:var(--navy)}
.loc-sub{font-size:11px;color:var(--gray);margin-top:1px}
.loc-divider{height:1px;background:#f0f4f8;margin:4px 0 8px 22px}
.driver-selected{background:var(--sky);border-radius:14px;padding:12px 14px;display:flex;align-items:center;gap:10px;margin:14px 0}
.ds-av{width:40px;height:40px;background:var(--blue);border-radius:50%;display:flex;align-items:center;justify-content:center;font-size:14px;font-weight:700;color:#fff;font-family:'Playfair Display',serif;flex-shrink:0}
.ds-info{flex:1}
.ds-name{font-size:14px;font-weight:500;color:var(--navy)}
.ds-meta{font-size:11px;color:var(--gray);margin-top:2px}
.ds-change{font-size:12px;color:var(--blue);font-weight:500}
.fare-box{display:flex;justify-content:space-between;align-items:center;background:#fff;border:1.5px solid var(--light);border-radius:14px;padding:14px 16px;margin-bottom:14px}
.fare-left-col{}
.fare-label{font-size:12px;color:var(--gray)}
.fare-type{font-size:11px;color:var(--gray);margin-top:2px}
.fare-amount{font-family:'Playfair Display',serif;font-size:24px;font-weight:700;color:var(--navy)}
.confirm-btn{width:100%;background:var(--blue);color:#fff;border:none;border-radius:14px;padding:16px;font-size:16px;font-weight:500;font-family:'DM Sans',sans-serif;cursor:pointer;transition:all .2s;display:flex;align-items:center;justify-content:center;gap:8px}
.confirm-btn:active{background:#1560d4;transform:scale(.98)}

/* ===== SCREEN 3: TRACKING ===== */
.tracking-map{height:300px;background:#d8e4f0;position:relative;overflow:hidden}
.tm-grid{position:absolute;inset:0;background:repeating-linear-gradient(0deg,rgba(27,111,234,.04) 0,rgba(27,111,234,.04) 1px,transparent 1px,transparent 44px),repeating-linear-gradient(90deg,rgba(27,111,234,.04) 0,rgba(27,111,234,.04) 1px,transparent 1px,transparent 44px)}
.tm-road-h{position:absolute;top:50%;left:0;right:0;height:20px;background:rgba(255,255,255,.85);transform:translateY(-50%)}
.tm-road-v{position:absolute;left:42%;top:0;bottom:0;width:14px;background:rgba(255,255,255,.85)}
.tm-road-h2{position:absolute;top:78%;left:0;right:0;height:10px;background:rgba(255,255,255,.7);transform:translateY(-50%)}
.moving-car{position:absolute;font-size:22px;animation:trackCar 4s ease-in-out infinite alternate;filter:drop-shadow(0 2px 4px rgba(0,0,0,.2))}
@keyframes trackCar{0%{top:48%;left:20%}50%{top:46%;left:40%}100%{top:44%;left:55%}}
.pulse-outer{position:absolute;top:43%;left:56%;width:32px;height:32px;transform:translate(-50%,-50%)}
.pulse-ring{position:absolute;inset:0;border:2px solid var(--blue);border-radius:50%;animation:pulsate 1.5s infinite;opacity:0}
@keyframes pulsate{0%{transform:scale(.8);opacity:.8}100%{transform:scale(2.2);opacity:0}}
.dest-pin{position:absolute;top:40%;left:58%}
.tm-back{position:absolute;top:12px;left:12px;width:36px;height:36px;background:#fff;border-radius:50%;display:flex;align-items:center;justify-content:center;cursor:pointer;box-shadow:0 2px 8px rgba(0,0,0,.12)}
.tm-share{position:absolute;top:12px;right:12px;width:36px;height:36px;background:#fff;border-radius:50%;display:flex;align-items:center;justify-content:center;cursor:pointer;box-shadow:0 2px 8px rgba(0,0,0,.12)}
.track-panel{background:#fff;border-radius:24px 24px 0 0;margin-top:-20px;padding:8px 20px 20px}
.tp-handle{width:36px;height:4px;background:#e5e9f0;border-radius:2px;margin:0 auto 16px}
.eta-row{display:flex;align-items:center;justify-content:center;gap:0;margin-bottom:16px;position:relative}
.eta-big{font-family:'Playfair Display',serif;font-size:48px;font-weight:900;color:var(--navy);line-height:1}
.eta-unit{font-size:14px;color:var(--gray);align-self:flex-end;margin-bottom:10px;margin-left:4px}
.eta-sub{font-size:13px;color:var(--gray);text-align:center;margin-top:-4px;margin-bottom:16px}
.track-driver{display:flex;align-items:center;gap:12px;background:var(--sky);border-radius:16px;padding:14px;margin-bottom:16px}
.td-av{width:44px;height:44px;background:var(--blue);border-radius:50%;display:flex;align-items:center;justify-content:center;font-family:'Playfair Display',serif;font-size:16px;font-weight:700;color:#fff;flex-shrink:0}
.td-name{font-size:15px;font-weight:500;color:var(--navy)}
.td-meta{font-size:12px;color:var(--gray);margin-top:2px}
.td-actions{display:flex;gap:8px;margin-left:auto}
.td-btn{width:38px;height:38px;border-radius:50%;background:#fff;display:flex;align-items:center;justify-content:center;border:1.5px solid var(--light);cursor:pointer;transition:all .2s}
.td-btn:active{transform:scale(.9)}
.progress-track{background:#f0f4f8;border-radius:8px;height:6px;overflow:hidden;margin-bottom:8px}
.progress-fill{height:100%;background:var(--blue);border-radius:8px;width:55%;transition:width 1s ease}
.progress-labels{display:flex;justify-content:space-between;font-size:10px;color:var(--gray);margin-bottom:16px}
.sos-row{display:flex;gap:10px}
.sos-btn{flex:1;background:var(--red);color:#fff;border:none;border-radius:12px;padding:13px;font-size:13px;font-weight:500;font-family:'DM Sans',sans-serif;cursor:pointer;transition:all .2s}
.sos-btn:active{background:#e0001f;transform:scale(.97)}
.share-loc-btn{flex:2;background:var(--sky);color:var(--blue);border:none;border-radius:12px;padding:13px;font-size:13px;font-weight:500;font-family:'DM Sans',sans-serif;cursor:pointer;transition:all .2s}
.share-loc-btn:active{background:#d0e4fc;transform:scale(.97)}

/* ===== SCREEN 4: PAYMENT ===== */
.pay-top{background:var(--navy);padding:24px 24px 32px;text-align:center;position:relative;overflow:hidden}
.pt-glow{position:absolute;width:200px;height:200px;background:radial-gradient(circle,rgba(0,200,150,.2) 0%,transparent 70%);top:50%;left:50%;transform:translate(-50%,-50%)}
.pt-check{width:60px;height:60px;background:var(--green);border-radius:50%;display:flex;align-items:center;justify-content:center;margin:0 auto 14px;position:relative;z-index:2;animation:popIn .4s cubic-bezier(.175,.885,.32,1.275) both}
@keyframes popIn{from{transform:scale(0)}to{transform:scale(1)}}
.pt-title{font-family:'Playfair Display',serif;font-size:22px;color:#fff;margin-bottom:4px;position:relative;z-index:2}
.pt-sub{font-size:13px;color:rgba(255,255,255,.5);position:relative;z-index:2}
.pay-card{background:#fff;border-radius:24px 24px 0 0;margin-top:-16px;padding:8px 20px 20px}
.pc-handle{width:36px;height:4px;background:#e5e9f0;border-radius:2px;margin:0 auto 18px}
.fare-breakdown{margin-bottom:16px;border:1.5px solid var(--light);border-radius:16px;overflow:hidden}
.fb-row{display:flex;justify-content:space-between;padding:12px 16px;border-bottom:1px solid #f5f7fa;font-size:13px}
.fb-row:last-child{border-bottom:none;font-weight:500;font-size:15px;background:#fafbfd}
.fb-label{color:var(--gray)}.fb-amount{color:var(--navy)}
.pay-methods-label{font-size:12px;font-weight:500;color:var(--gray);letter-spacing:.04em;text-transform:uppercase;margin-bottom:10px}
.pay-methods{display:flex;gap:8px;margin-bottom:16px}
.pm{flex:1;padding:12px 8px;border:1.5px solid var(--light);border-radius:14px;text-align:center;cursor:pointer;transition:all .2s}
.pm.on{border-color:var(--blue);background:var(--sky)}
.pm-icon{font-size:20px;margin-bottom:5px}
.pm-label{font-size:11px;color:var(--gray);font-weight:500}
.pm.on .pm-label{color:var(--blue)}
.rate-section{background:var(--sky);border-radius:16px;padding:16px;margin-bottom:16px;text-align:center}
.rate-label{font-size:13px;color:var(--gray);margin-bottom:12px}
.stars-row{display:flex;gap:8px;justify-content:center;margin-bottom:10px}
.star{font-size:30px;color:#e5e9f0;cursor:pointer;transition:all .2s;line-height:1}
.star.on{color:var(--amber);transform:scale(1.1)}
.rate-text{font-size:12px;color:var(--gray)}
.pay-now-btn{width:100%;background:var(--blue);color:#fff;border:none;border-radius:14px;padding:16px;font-size:16px;font-weight:500;font-family:'DM Sans',sans-serif;cursor:pointer;display:flex;align-items:center;justify-content:center;gap:8px;transition:all .2s}
.pay-now-btn:active{background:#1560d4;transform:scale(.98)}

/* ===== SCREEN 5: HISTORY ===== */
.hist-header{background:#fff;padding:16px 20px;border-bottom:1px solid var(--light)}
.hist-title{font-size:20px;font-weight:500;color:var(--navy);font-family:'Playfair Display',serif}
.hist-filter{display:flex;gap:8px;padding:14px 16px 6px;overflow-x:auto}
.hist-filter::-webkit-scrollbar{display:none}
.hf{background:#fff;border:1.5px solid var(--light);border-radius:100px;padding:7px 14px;font-size:12px;font-weight:500;color:var(--gray);white-space:nowrap;cursor:pointer;flex-shrink:0}
.hf.on{background:var(--blue);color:#fff;border-color:var(--blue)}
.trip-history{padding:8px 16px 16px;display:flex;flex-direction:column;gap:10px}
.trip-card{background:#fff;border-radius:16px;padding:14px 16px;border:1px solid #eef0f5;cursor:pointer;transition:all .2s}
.trip-card:active{transform:scale(.98)}
.tc-top{display:flex;align-items:center;gap:10px;margin-bottom:10px}
.tc-av{width:40px;height:40px;border-radius:50%;display:flex;align-items:center;justify-content:center;font-family:'Playfair Display',serif;font-size:14px;font-weight:700;color:#fff;flex-shrink:0}
.tc-driver{flex:1}
.tc-name{font-size:14px;font-weight:500;color:var(--navy)}
.tc-date{font-size:11px;color:var(--gray);margin-top:2px}
.tc-amount{font-family:'Playfair Display',serif;font-size:18px;font-weight:700;color:var(--navy)}
.tc-route{display:flex;align-items:center;gap:6px;font-size:12px;color:var(--gray)}
.tc-dot{width:8px;height:8px;border-radius:50%;flex-shrink:0}
.tc-arrow{color:var(--light);font-size:14px}
.tc-bottom{display:flex;align-items:center;justify-content:space-between;margin-top:10px;padding-top:10px;border-top:1px solid #f5f7fa}
.tc-type{background:var(--sky);color:var(--blue);font-size:10px;font-weight:500;padding:3px 9px;border-radius:100px}
.tc-stars{color:var(--amber);font-size:12px;letter-spacing:1px}
.tc-rebook{font-size:12px;color:var(--blue);font-weight:500}

/* ===== SCREEN 6: PROFILE ===== */
.prof-header{background:var(--blue);padding:24px 20px 32px;text-align:center;position:relative;overflow:hidden}
.ph-bg{position:absolute;inset:0;background-image:linear-gradient(rgba(255,255,255,.04) 1px,transparent 1px),linear-gradient(90deg,rgba(255,255,255,.04) 1px,transparent 1px);background-size:28px 28px}
.prof-av{width:72px;height:72px;background:rgba(255,255,255,.2);border-radius:50%;display:flex;align-items:center;justify-content:center;font-family:'Playfair Display',serif;font-size:28px;font-weight:700;color:#fff;margin:0 auto 12px;border:3px solid rgba(255,255,255,.3);position:relative;z-index:2}
.prof-name{font-size:20px;font-weight:500;color:#fff;font-family:'Playfair Display',serif;position:relative;z-index:2}
.prof-phone{font-size:13px;color:rgba(255,255,255,.6);margin-top:4px;position:relative;z-index:2}
.prof-stats{display:flex;margin:0 16px;margin-top:-20px;background:#fff;border-radius:16px;padding:14px;box-shadow:0 4px 16px rgba(0,0,0,.08);position:relative;z-index:3}
.ps-item{flex:1;text-align:center}
.ps-val{font-size:20px;font-weight:500;color:var(--navy);font-family:'Playfair Display',serif}
.ps-label{font-size:10px;color:var(--gray);margin-top:2px;letter-spacing:.03em}
.ps-div{width:1px;background:var(--light)}
.prof-section{padding:16px 16px 0}
.prof-sec-title{font-size:11px;font-weight:500;color:var(--gray);text-transform:uppercase;letter-spacing:.06em;margin-bottom:10px;padding:0 4px}
.prof-row{display:flex;align-items:center;gap:12px;background:#fff;border-radius:14px;padding:14px;margin-bottom:6px;cursor:pointer;transition:all .2s}
.prof-row:active{background:#f8fafc}
.pr-icon{width:38px;height:38px;border-radius:10px;display:flex;align-items:center;justify-content:center;flex-shrink:0}
.pr-text{flex:1}
.pr-title{font-size:14px;color:var(--navy);font-weight:500}
.pr-sub{font-size:11px;color:var(--gray);margin-top:2px}
.pr-arrow{color:#ccc;font-size:16px}
.pr-badge{font-size:10px;font-weight:500;padding:2px 8px;border-radius:100px}

/* ANIMATIONS */
@keyframes slideUp{from{transform:translateY(20px);opacity:0}to{transform:translateY(0);opacity:1}}
.animate-in{animation:slideUp .3s ease both}

/* TOAST */
.toast{position:absolute;bottom:96px;left:20px;right:20px;background:var(--navy);color:#fff;border-radius:14px;padding:14px 16px;font-size:13px;font-weight:500;display:flex;align-items:center;gap:10px;z-index:200;transform:translateY(20px);opacity:0;transition:all .3s;pointer-events:none}
.toast.show{transform:translateY(0);opacity:1}
.toast-icon{width:24px;height:24px;background:var(--green);border-radius:50%;display:flex;align-items:center;justify-content:center;flex-shrink:0}
</style>
</head>
<body>

<div class="device">
  <div class="device-inner">
    <div class="notch"></div>

    <!-- STATUS BAR -->
    <div class="status-bar" id="status-bar">
      <span class="sb-time" id="sb-time">9:41</span>
      <div class="sb-icons">
        <svg width="16" height="12" viewBox="0 0 16 12" fill="none"><rect x="0" y="4" width="3" height="8" rx="1" fill="currentColor" opacity=".4"/><rect x="4.5" y="2.5" width="3" height="9.5" rx="1" fill="currentColor" opacity=".6"/><rect x="9" y="1" width="3" height="11" rx="1" fill="currentColor" opacity=".8"/><rect x="13.5" y="0" width="2.5" height="12" rx="1" fill="currentColor"/></svg>
        <span>4G</span>
        <svg width="25" height="12" viewBox="0 0 25 12" fill="none"><rect x="0.5" y="0.5" width="21" height="11" rx="3.5" stroke="currentColor" stroke-opacity=".35"/><rect x="2" y="2" width="16" height="8" rx="2" fill="currentColor"/><path d="M23 4.5V7.5C23.8 7.2 24.5 6.5 24.5 6C24.5 5.5 23.8 4.8 23 4.5Z" fill="currentColor" fill-opacity=".4"/></svg>
      </div>
    </div>

    <!-- SCREEN 1: HOME -->
    <div class="screen active" id="s-home">
      <div class="home-header">
        <div class="hh-grid"></div>
        <div class="hh-content">
          <div class="hh-top">
            <div><div class="hh-greeting">Good morning,</div><div class="hh-name">Karthik</div></div>
            <div class="hh-avatar">K</div>
          </div>
          <div class="hh-loc"><div class="hh-loc-dot"></div><span>BHEL Nagar, Trichy</span></div>
          <div class="search-wrap" onclick="goTo('s-booking')">
            <div class="search-icon"><svg width="16" height="16" viewBox="0 0 16 16" fill="none"><circle cx="7" cy="7" r="5" stroke="white" stroke-width="1.5"/><path d="M11 11L14 14" stroke="white" stroke-width="1.5" stroke-linecap="round"/></svg></div>
            <div class="search-input">Where do you need a driver?</div>
            <div class="search-filter"><svg width="14" height="14" viewBox="0 0 14 14" fill="none"><path d="M1 3H13M3 7H11M5 11H9" stroke="#1B6FEA" stroke-width="1.4" stroke-linecap="round"/></svg></div>
          </div>
        </div>
      </div>
      <div class="quick-pills">
        <div class="qp on">Hourly</div>
        <div class="qp">Full day</div>
        <div class="qp">Outstation</div>
        <div class="qp">Monthly</div>
        <div class="qp">Airport</div>
      </div>
      <div class="services-strip">
        <div class="svc-row">
          <div class="svc-item featured" onclick="goTo('s-booking')">
            <div class="svc-icon-wrap" style="background:rgba(27,111,234,.1)"><svg width="20" height="20" viewBox="0 0 20 20" fill="none"><circle cx="10" cy="10" r="7" stroke="#1B6FEA" stroke-width="1.4"/><path d="M10 6V10L13 12" stroke="#1B6FEA" stroke-width="1.4" stroke-linecap="round"/></svg></div>
            <div class="svc-name">Hourly</div><div class="svc-price">₹200/hr</div>
          </div>
          <div class="svc-item" onclick="goTo('s-booking')">
            <div class="svc-icon-wrap" style="background:#E1F5EE"><svg width="20" height="20" viewBox="0 0 20 20" fill="none"><rect x="3" y="4" width="14" height="12" rx="2" stroke="#00C896" stroke-width="1.4"/><path d="M3 8H17M7 4V6M13 4V6" stroke="#00C896" stroke-width="1.4" stroke-linecap="round"/></svg></div>
            <div class="svc-name">Full day</div><div class="svc-price">₹1,500</div>
          </div>
          <div class="svc-item" onclick="goTo('s-booking')">
            <div class="svc-icon-wrap" style="background:#FAECE7"><svg width="20" height="20" viewBox="0 0 20 20" fill="none"><path d="M2 10L4 6H16L18 10V14H2V10Z" stroke="#FF4757" stroke-width="1.4" stroke-linejoin="round"/><circle cx="6" cy="14" r="1.5" fill="#FF4757"/><circle cx="14" cy="14" r="1.5" fill="#FF4757"/></svg></div>
            <div class="svc-name">Outstation</div><div class="svc-price">₹2,000</div>
          </div>
          <div class="svc-item" onclick="goTo('s-booking')">
            <div class="svc-icon-wrap" style="background:#EEEDFE"><svg width="20" height="20" viewBox="0 0 20 20" fill="none"><path d="M10 2L12.5 7H18L13.5 10L15 15.5L10 12.5L5 15.5L6.5 10L2 7H7.5L10 2Z" fill="#534AB7"/></svg></div>
            <div class="svc-name">Monthly</div><div class="svc-price">₹12k/mo</div>
          </div>
        </div>
      </div>
      <div class="section-title-row"><div class="st-label">Nearby Pilotos</div><div class="st-link">See all</div></div>
      <div class="driver-list">
        <div class="dcard" onclick="goTo('s-booking')">
          <div class="dc-av" style="background:#1B6FEA"><span>M</span><div class="dc-online"></div></div>
          <div class="dc-info">
            <div class="dc-name">Murugan K.</div>
            <div class="dc-meta">★ 4.9 · 312 trips <span class="dc-verified">Verified</span></div>
          </div>
          <div class="dc-right"><div class="dc-eta">8 min</div><div class="dc-eta-lbl">away</div><div class="dc-rate">★ 4.9</div></div>
        </div>
        <div class="dcard" onclick="goTo('s-booking')">
          <div class="dc-av" style="background:#0A1628"><span>R</span><div class="dc-online"></div></div>
          <div class="dc-info">
            <div class="dc-name">Ravi Shankar</div>
            <div class="dc-meta">★ 4.8 · 207 trips <span class="dc-verified">Verified</span></div>
          </div>
          <div class="dc-right"><div class="dc-eta">12 min</div><div class="dc-eta-lbl">away</div><div class="dc-rate">★ 4.8</div></div>
        </div>
        <div class="dcard" onclick="goTo('s-booking')">
          <div class="dc-av" style="background:#00C896"><span>P</span><div class="dc-online"></div></div>
          <div class="dc-info">
            <div class="dc-name">Prakash V.</div>
            <div class="dc-meta">★ 5.0 · 480 trips <span class="dc-verified">Verified</span></div>
          </div>
          <div class="dc-right"><div class="dc-eta">15 min</div><div class="dc-eta-lbl">away</div><div class="dc-rate">★ 5.0</div></div>
        </div>
        <div class="dcard" onclick="goTo('s-booking')">
          <div class="dc-av" style="background:#534AB7"><span>S</span><div class="dc-online"></div></div>
          <div class="dc-info">
            <div class="dc-name">Senthil Kumar</div>
            <div class="dc-meta">★ 4.7 · 156 trips <span class="dc-verified">Verified</span></div>
          </div>
          <div class="dc-right"><div class="dc-eta">18 min</div><div class="dc-eta-lbl">away</div><div class="dc-rate">★ 4.7</div></div>
        </div>
      </div>
    </div>

    <!-- SCREEN 2: BOOKING -->
    <div class="screen" id="s-booking">
      <div class="booking-map">
        <div class="bm-grid"></div>
        <div class="bm-road-h"></div><div class="bm-road-h2"></div>
        <div class="bm-road-v"></div><div class="bm-road-v2"></div>
        <div class="bm-route"></div>
        <div class="bm-pin-from"><div class="pin-dot" style="background:#1B6FEA"></div><div class="pin-label">You</div></div>
        <div class="bm-pin-to"><div class="pin-dot" style="background:#FF4757"></div><div class="pin-label">Dest</div></div>
        <div class="bm-car">🚗</div>
        <div class="bm-back-btn" onclick="goTo('s-home')"><svg width="16" height="16" viewBox="0 0 16 16" fill="none"><path d="M10 12L6 8L10 4" stroke="#0A1628" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/></svg></div>
      </div>
      <div class="booking-sheet">
        <div class="sheet-handle"></div>
        <div class="booking-sheet-title">Confirm booking</div>
        <div class="loc-row">
          <div class="loc-dot-wrap">
            <div class="loc-dot" style="background:#1B6FEA"></div>
            <div class="loc-line"></div>
            <div class="loc-dot" style="background:#FF4757"></div>
          </div>
          <div style="flex:1">
            <div style="margin-bottom:16px">
              <div class="loc-main">BHEL Gate, Trichy</div>
              <div class="loc-sub">Tiruchirappalli 620014</div>
            </div>
            <div>
              <div class="loc-main">Kaveri Hospital</div>
              <div class="loc-sub">Trichy Road, 620010</div>
            </div>
          </div>
        </div>
        <div class="driver-selected">
          <div class="ds-av">M</div>
          <div class="ds-info">
            <div class="ds-name">Murugan K.</div>
            <div class="ds-meta">★ 4.9 · 312 trips · Verified ✓</div>
          </div>
          <div class="ds-change">Change</div>
        </div>
        <div class="fare-box">
          <div class="fare-left-col">
            <div class="fare-label">Estimated fare</div>
            <div class="fare-type">Hourly · 2 hours</div>
          </div>
          <div class="fare-amount">₹400</div>
        </div>
        <button class="confirm-btn" onclick="goTo('s-tracking')">
          <svg width="18" height="18" viewBox="0 0 18 18" fill="none"><path d="M9 2L15 6L9 10V7L4 7V5L9 5V2Z" fill="white"/><circle cx="14" cy="13" r="2.5" fill="#00C896"/></svg>
          Confirm booking
        </button>
      </div>
    </div>

    <!-- SCREEN 3: TRACKING -->
    <div class="screen" id="s-tracking">
      <div class="tracking-map">
        <div class="tm-grid"></div>
        <div class="tm-road-h"></div><div class="tm-road-v"></div><div class="tm-road-h2"></div>
        <div class="moving-car">🚗</div>
        <div class="pulse-outer"><div class="pulse-ring"></div></div>
        <div class="dest-pin"><div class="pin-dot" style="background:#FF4757;width:14px;height:14px;border:3px solid #fff;border-radius:50%;box-shadow:0 2px 8px rgba(255,71,87,.4)"></div></div>
        <div class="tm-back" onclick="goTo('s-home')"><svg width="16" height="16" viewBox="0 0 16 16" fill="none"><path d="M10 12L6 8L10 4" stroke="#0A1628" stroke-width="1.5" stroke-linecap="round"/></svg></div>
        <div class="tm-share"><svg width="16" height="16" viewBox="0 0 16 16" fill="none"><circle cx="12" cy="3" r="1.5" stroke="#0A1628" stroke-width="1.3"/><circle cx="4" cy="8" r="1.5" stroke="#0A1628" stroke-width="1.3"/><circle cx="12" cy="13" r="1.5" stroke="#0A1628" stroke-width="1.3"/><path d="M5.5 7.2L10.5 4M5.5 8.8L10.5 12" stroke="#0A1628" stroke-width="1.3"/></svg></div>
      </div>
      <div class="track-panel">
        <div class="tp-handle"></div>
        <div style="text-align:center">
          <div style="display:inline-flex;align-items:baseline;gap:2px">
            <div class="eta-big" id="eta-countdown">8</div>
            <div class="eta-unit">min</div>
          </div>
          <div class="eta-sub">Murugan is on the way to you</div>
        </div>
        <div class="track-driver">
          <div class="td-av">M</div>
          <div style="flex:1">
            <div class="td-name">Murugan K.</div>
            <div class="td-meta">Maruti Swift · TN 45 BK 4892</div>
          </div>
          <div class="td-actions">
            <div class="td-btn"><svg width="16" height="16" viewBox="0 0 16 16" fill="none"><path d="M2.5 2.5L4.8 3.9L4 6.2C5 8 6.3 9.3 8.2 10L10.2 9.1L11.5 11.5C11.5 11.5 9.7 13 8 12.3C5 10.8 1.5 7.5 2.3 4.8C2.6 3 2.5 2.5 2.5 2.5Z" stroke="#1B6FEA" stroke-width="1.2"/></svg></div>
            <div class="td-btn"><svg width="16" height="16" viewBox="0 0 16 16" fill="none"><path d="M8 1.5C4.41 1.5 1.5 4.41 1.5 8C1.5 11.59 4.41 14.5 8 14.5C11.59 14.5 14.5 11.59 14.5 8" stroke="#1B6FEA" stroke-width="1.2" stroke-linecap="round"/><path d="M10 1.5L14.5 1.5L14.5 6" stroke="#1B6FEA" stroke-width="1.2" stroke-linecap="round" stroke-linejoin="round"/><path d="M14.5 1.5L9 7" stroke="#1B6FEA" stroke-width="1.2" stroke-linecap="round"/></svg></div>
          </div>
        </div>
        <div class="progress-track"><div class="progress-fill" id="prog-fill"></div></div>
        <div class="progress-labels"><span>Confirmed</span><span>On the way</span><span>Arrived</span></div>
        <div class="sos-row">
          <button class="sos-btn">SOS</button>
          <button class="share-loc-btn" onclick="showToast('Location shared with family')">Share live location</button>
        </div>
      </div>
    </div>

    <!-- SCREEN 4: PAYMENT -->
    <div class="screen" id="s-payment">
      <div class="pay-top">
        <div class="pt-glow"></div>
        <div class="pt-check"><svg width="26" height="26" viewBox="0 0 26 26" fill="none"><path d="M6 13L10.5 17.5L20 8" stroke="white" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round"/></svg></div>
        <div class="pt-title">Trip complete!</div>
        <div class="pt-sub">Great ride with Murugan K.</div>
      </div>
      <div class="pay-card">
        <div class="pc-handle"></div>
        <div class="fare-breakdown">
          <div class="fb-row"><span class="fb-label">Base fare (2 hrs)</span><span class="fb-amount">₹400</span></div>
          <div class="fb-row"><span class="fb-label">Platform fee</span><span class="fb-amount">₹20</span></div>
          <div class="fb-row"><span class="fb-label">GST (5%)</span><span class="fb-amount">₹21</span></div>
          <div class="fb-row"><span class="fb-label">Total</span><span class="fb-amount">₹441</span></div>
        </div>
        <div class="pay-methods-label">Pay with</div>
        <div class="pay-methods">
          <div class="pm on" onclick="selectPay(this)"><div class="pm-icon">G</div><div class="pm-label">GPay</div></div>
          <div class="pm" onclick="selectPay(this)"><div class="pm-icon">💳</div><div class="pm-label">Card</div></div>
          <div class="pm" onclick="selectPay(this)"><div class="pm-icon">💵</div><div class="pm-label">Cash</div></div>
        </div>
        <div class="rate-section">
          <div class="rate-label">How was Murugan K.?</div>
          <div class="stars-row" id="stars-row">
            <span class="star on" data-i="0">★</span>
            <span class="star on" data-i="1">★</span>
            <span class="star on" data-i="2">★</span>
            <span class="star on" data-i="3">★</span>
            <span class="star on" data-i="4">★</span>
          </div>
          <div class="rate-text" id="rate-text">Excellent!</div>
        </div>
        <button class="pay-now-btn" onclick="showToast('Payment of ₹441 successful!')">
          <svg width="18" height="18" viewBox="0 0 18 18" fill="none"><rect x="1.5" y="4.5" width="15" height="11" rx="2" stroke="white" stroke-width="1.4"/><path d="M1.5 8H16.5" stroke="white" stroke-width="1.4"/><path d="M5 12H8" stroke="white" stroke-width="1.4" stroke-linecap="round"/></svg>
          Pay ₹441
        </button>
      </div>
    </div>

    <!-- SCREEN 5: HISTORY -->
    <div class="screen" id="s-history">
      <div class="hist-header">
        <div class="hist-title">My trips</div>
      </div>
      <div class="hist-filter">
        <div class="hf on">All</div>
        <div class="hf">This month</div>
        <div class="hf">Hourly</div>
        <div class="hf">Full day</div>
        <div class="hf">Outstation</div>
      </div>
      <div class="trip-history">
        <div class="trip-card">
          <div class="tc-top"><div class="tc-av" style="background:#1B6FEA">M</div><div class="tc-driver"><div class="tc-name">Murugan K.</div><div class="tc-date">Today · 9:41 AM</div></div><div class="tc-amount">₹441</div></div>
          <div class="tc-route"><div class="tc-dot" style="background:#1B6FEA"></div><span>BHEL Gate</span><div class="tc-arrow">›</div><span>Kaveri Hospital</span></div>
          <div class="tc-bottom"><span class="tc-type">Hourly · 2 hrs</span><span class="tc-stars">★★★★★</span><span class="tc-rebook" onclick="goTo('s-booking')">Rebook</span></div>
        </div>
        <div class="trip-card">
          <div class="tc-top"><div class="tc-av" style="background:#534AB7">S</div><div class="tc-driver"><div class="tc-name">Senthil K.</div><div class="tc-date">Yesterday · 8:00 AM</div></div><div class="tc-amount">₹1,545</div></div>
          <div class="tc-route"><div class="tc-dot" style="background:#1B6FEA"></div><span>Thillai Nagar</span><div class="tc-arrow">›</div><span>NIT Trichy</span></div>
          <div class="tc-bottom"><span class="tc-type">Full day</span><span class="tc-stars">★★★★★</span><span class="tc-rebook" onclick="goTo('s-booking')">Rebook</span></div>
        </div>
        <div class="trip-card">
          <div class="tc-top"><div class="tc-av" style="background:#0A1628">R</div><div class="tc-driver"><div class="tc-name">Ravi Shankar</div><div class="tc-date">12 Jan · 6:30 AM</div></div><div class="tc-amount">₹2,060</div></div>
          <div class="tc-route"><div class="tc-dot" style="background:#1B6FEA"></div><span>Trichy</span><div class="tc-arrow">›</div><span>Chennai</span></div>
          <div class="tc-bottom"><span class="tc-type">Outstation</span><span class="tc-stars">★★★★★</span><span class="tc-rebook" onclick="goTo('s-booking')">Rebook</span></div>
        </div>
        <div class="trip-card">
          <div class="tc-top"><div class="tc-av" style="background:#00C896">P</div><div class="tc-driver"><div class="tc-name">Prakash V.</div><div class="tc-date">10 Jan · 9:00 AM</div></div><div class="tc-amount">₹630</div></div>
          <div class="tc-route"><div class="tc-dot" style="background:#1B6FEA"></div><span>BHEL Nagar</span><div class="tc-arrow">›</div><span>Trichy Airport</span></div>
          <div class="tc-bottom"><span class="tc-type">Hourly · 3 hrs</span><span class="tc-stars">★★★★★</span><span class="tc-rebook" onclick="goTo('s-booking')">Rebook</span></div>
        </div>
      </div>
    </div>

    <!-- SCREEN 6: PROFILE -->
    <div class="screen" id="s-profile">
      <div class="prof-header">
        <div class="ph-bg"></div>
        <div class="prof-av">K</div>
        <div class="prof-name">Karthik Kumar</div>
        <div class="prof-phone">+91 98765 43210 · Trichy</div>
      </div>
      <div class="prof-stats">
        <div class="ps-item"><div class="ps-val">28</div><div class="ps-label">Total trips</div></div>
        <div class="ps-div"></div>
        <div class="ps-item"><div class="ps-val">4.9★</div><div class="ps-label">Avg rating</div></div>
        <div class="ps-div"></div>
        <div class="ps-item"><div class="ps-val">₹8.2k</div><div class="ps-label">Total spent</div></div>
      </div>
      <div class="prof-section" style="margin-top:16px">
        <div class="prof-sec-title">Account</div>
        <div class="prof-row"><div class="pr-icon" style="background:#E6F1FB"><svg width="18" height="18" viewBox="0 0 18 18" fill="none"><circle cx="9" cy="6" r="3.5" stroke="#1B6FEA" stroke-width="1.3"/><path d="M2 16C2 12.686 5.134 10 9 10C12.866 10 16 12.686 16 16" stroke="#1B6FEA" stroke-width="1.3" stroke-linecap="round"/></svg></div><div class="pr-text"><div class="pr-title">Personal details</div><div class="pr-sub">Karthik Kumar · +91 98765 43210</div></div><div class="pr-arrow">›</div></div>
        <div class="prof-row"><div class="pr-icon" style="background:#E1F5EE"><svg width="18" height="18" viewBox="0 0 18 18" fill="none"><rect x="2" y="5" width="14" height="10" rx="2" stroke="#00C896" stroke-width="1.3"/><path d="M2 9H16M6 5V3.5M12 5V3.5" stroke="#00C896" stroke-width="1.3" stroke-linecap="round"/></svg></div><div class="pr-text"><div class="pr-title">Payment methods</div><div class="pr-sub">GPay · SBI Card linked</div></div><div class="pr-arrow">›</div></div>
        <div class="prof-row"><div class="pr-icon" style="background:#FAEEDA"><svg width="18" height="18" viewBox="0 0 18 18" fill="none"><path d="M9 1.5L10.9 5.5H15.3L11.7 8L13.1 12.5L9 10L4.9 12.5L6.3 8L2.7 5.5H7.1L9 1.5Z" stroke="#854F0B" stroke-width="1.3" stroke-linejoin="round"/></svg></div><div class="pr-text"><div class="pr-title">Piloto rewards</div><div class="pr-sub">240 points · Silver member</div></div><span class="pr-badge" style="background:#FAEEDA;color:#633806">240 pts</span></div>
      </div>
      <div class="prof-section">
        <div class="prof-sec-title">Safety</div>
        <div class="prof-row"><div class="pr-icon" style="background:#FCEBEB"><svg width="18" height="18" viewBox="0 0 18 18" fill="none"><path d="M9 1.5L15 4.5V9C15 12.5 12.5 15.5 9 16.5C5.5 15.5 3 12.5 3 9V4.5L9 1.5Z" stroke="#A32D2D" stroke-width="1.3"/></svg></div><div class="pr-text"><div class="pr-title">Emergency contacts</div><div class="pr-sub">2 contacts added</div></div><div class="pr-arrow">›</div></div>
        <div class="prof-row"><div class="pr-icon" style="background:#E6F1FB"><svg width="18" height="18" viewBox="0 0 18 18" fill="none"><circle cx="9" cy="9" r="7" stroke="#1B6FEA" stroke-width="1.3"/><path d="M9 5V9L12 11" stroke="#1B6FEA" stroke-width="1.3" stroke-linecap="round"/></svg></div><div class="pr-text"><div class="pr-title">Trip history</div><div class="pr-sub">28 trips completed</div></div><div class="pr-arrow">›</div></div>
      </div>
    </div>

    <!-- TOAST -->
    <div class="toast" id="toast">
      <div class="toast-icon"><svg width="12" height="12" viewBox="0 0 12 12" fill="none"><path d="M2 6L5 9L10 3" stroke="white" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/></svg></div>
      <span id="toast-msg">Done!</span>
    </div>

    <!-- BOTTOM NAV -->
    <div class="bottom-nav">
      <button class="bn-item on" onclick="goTo('s-home',this)" id="bn-home">
        <div class="bn-icon"><svg width="22" height="22" viewBox="0 0 22 22" fill="none"><path d="M3 10L11 3L19 10V20H14V15H8V20H3V10Z" fill="#1B6FEA"/></svg></div>
        <div class="bn-label" style="color:var(--blue)">Home</div>
        <div class="bn-indicator"></div>
      </button>
      <button class="bn-item" onclick="goTo('s-booking',this)" id="bn-booking">
        <div class="bn-icon"><svg width="22" height="22" viewBox="0 0 22 22" fill="none"><path d="M11 2L18 6.5L11 11V7.5L5 7.5V4.5L11 4.5V2Z" stroke="#bbb" stroke-width="1.5" fill="none"/><circle cx="17" cy="14" r="3" stroke="#bbb" stroke-width="1.3"/></svg></div>
        <div class="bn-label">Book</div>
        <div class="bn-indicator"></div>
      </button>
      <button class="bn-item" onclick="goTo('s-history',this)" id="bn-history">
        <div class="bn-icon"><svg width="22" height="22" viewBox="0 0 22 22" fill="none"><circle cx="11" cy="11" r="8" stroke="#bbb" stroke-width="1.5"/><path d="M11 7V11L14 13" stroke="#bbb" stroke-width="1.5" stroke-linecap="round"/></svg></div>
        <div class="bn-label">Trips</div>
        <div class="bn-indicator"></div>
      </button>
      <button class="bn-item" onclick="goTo('s-payment',this)" id="bn-payment">
        <div class="bn-icon"><svg width="22" height="22" viewBox="0 0 22 22" fill="none"><rect x="2" y="5" width="18" height="13" rx="2.5" stroke="#bbb" stroke-width="1.5"/><path d="M2 10H20" stroke="#bbb" stroke-width="1.5"/><path d="M6 15H10" stroke="#bbb" stroke-width="1.5" stroke-linecap="round"/></svg></div>
        <div class="bn-label">Pay</div>
        <div class="bn-indicator"></div>
      </button>
      <button class="bn-item" onclick="goTo('s-profile',this)" id="bn-profile">
        <div class="bn-icon"><svg width="22" height="22" viewBox="0 0 22 22" fill="none"><circle cx="11" cy="8" r="3.5" stroke="#bbb" stroke-width="1.5"/><path d="M4 19C4 15.686 7.134 13 11 13C14.866 13 18 15.686 18 19" stroke="#bbb" stroke-width="1.5" stroke-linecap="round"/></svg></div>
        <div class="bn-label">Profile</div>
        <div class="bn-indicator"></div>
      </button>
    </div>
  </div>
</div>

<script>
const screenMap = {
  's-home': 'bn-home',
  's-booking': 'bn-booking',
  's-tracking': 'bn-booking',
  's-payment': 'bn-payment',
  's-history': 'bn-history',
  's-profile': 'bn-profile'
};

const navIcons = {
  'bn-home': `<svg width="22" height="22" viewBox="0 0 22 22" fill="none"><path d="M3 10L11 3L19 10V20H14V15H8V20H3V10Z" fill="#1B6FEA"/></svg>`,
  'bn-booking': `<svg width="22" height="22" viewBox="0 0 22 22" fill="none"><path d="M11 2L18 6.5L11 11V7.5L5 7.5V4.5L11 4.5V2Z" fill="#1B6FEA"/><circle cx="17" cy="14" r="3" fill="#00C896"/></svg>`,
  'bn-history': `<svg width="22" height="22" viewBox="0 0 22 22" fill="none"><circle cx="11" cy="11" r="8" stroke="#1B6FEA" stroke-width="1.5"/><path d="M11 7V11L14 13" stroke="#1B6FEA" stroke-width="1.5" stroke-linecap="round"/></svg>`,
  'bn-payment': `<svg width="22" height="22" viewBox="0 0 22 22" fill="none"><rect x="2" y="5" width="18" height="13" rx="2.5" stroke="#1B6FEA" stroke-width="1.5"/><path d="M2 10H20" stroke="#1B6FEA" stroke-width="1.5"/><path d="M6 15H10" stroke="#1B6FEA" stroke-width="1.5" stroke-linecap="round"/></svg>`,
  'bn-profile': `<svg width="22" height="22" viewBox="0 0 22 22" fill="none"><circle cx="11" cy="8" r="3.5" fill="#1B6FEA"/><path d="M4 19C4 15.686 7.134 13 11 13C14.866 13 18 15.686 18 19" stroke="#1B6FEA" stroke-width="1.5" stroke-linecap="round"/></svg>`
};

const navIconsOff = {
  'bn-home': `<svg width="22" height="22" viewBox="0 0 22 22" fill="none"><path d="M3 10L11 3L19 10V20H14V15H8V20H3V10Z" stroke="#bbb" stroke-width="1.5" fill="none"/></svg>`,
  'bn-booking': `<svg width="22" height="22" viewBox="0 0 22 22" fill="none"><path d="M11 2L18 6.5L11 11V7.5L5 7.5V4.5L11 4.5V2Z" stroke="#bbb" stroke-width="1.5" fill="none"/><circle cx="17" cy="14" r="3" stroke="#bbb" stroke-width="1.3"/></svg>`,
  'bn-history': `<svg width="22" height="22" viewBox="0 0 22 22" fill="none"><circle cx="11" cy="11" r="8" stroke="#bbb" stroke-width="1.5"/><path d="M11 7V11L14 13" stroke="#bbb" stroke-width="1.5" stroke-linecap="round"/></svg>`,
  'bn-payment': `<svg width="22" height="22" viewBox="0 0 22 22" fill="none"><rect x="2" y="5" width="18" height="13" rx="2.5" stroke="#bbb" stroke-width="1.5"/><path d="M2 10H20" stroke="#bbb" stroke-width="1.5"/><path d="M6 15H10" stroke="#bbb" stroke-width="1.5" stroke-linecap="round"/></svg>`,
  'bn-profile': `<svg width="22" height="22" viewBox="0 0 22 22" fill="none"><circle cx="11" cy="8" r="3.5" stroke="#bbb" stroke-width="1.5"/><path d="M4 19C4 15.686 7.134 13 11 13C14.866 13 18 15.686 18 19" stroke="#bbb" stroke-width="1.5" stroke-linecap="round"/></svg>`
};

let current = 's-home';

function goTo(id, btnEl) {
  if(current === id) return;
  const prev = document.getElementById(current);
  const next = document.getElementById(id);
  if(!next) return;
  prev.classList.add('prev');
  setTimeout(() => { prev.classList.remove('active','prev'); }, 250);
  next.classList.add('active');
  current = id;

  // Update nav
  const bnId = screenMap[id];
  document.querySelectorAll('.bn-item').forEach(b => {
    b.classList.remove('on');
    b.querySelector('.bn-label').style.color = '#bbb';
    b.querySelector('.bn-icon').innerHTML = navIconsOff[b.id] || b.querySelector('.bn-icon').innerHTML;
  });
  const activeBn = document.getElementById(bnId);
  if(activeBn) {
    activeBn.classList.add('on');
    activeBn.querySelector('.bn-label').style.color = 'var(--blue)';
    activeBn.querySelector('.bn-icon').innerHTML = navIcons[bnId] || '';
  }

  // Special: start ETA countdown on tracking
  if(id === 's-tracking') startEtaCountdown();
}

function selectPay(el) {
  document.querySelectorAll('.pm').forEach(p => p.classList.remove('on'));
  el.classList.add('on');
}

// Star rating
document.querySelectorAll('.star').forEach((s, i, arr) => {
  s.addEventListener('click', () => {
    arr.forEach((x, j) => x.classList.toggle('on', j <= i));
    const labels = ['','Terrible','Bad','Okay','Good','Excellent!'];
    document.getElementById('rate-text').textContent = labels[i+1] || '';
  });
});

// Filter pills
document.querySelectorAll('.qp').forEach(p => {
  p.addEventListener('click', () => {
    document.querySelectorAll('.qp').forEach(x => x.classList.remove('on'));
    p.classList.add('on');
  });
});

document.querySelectorAll('.hf').forEach(p => {
  p.addEventListener('click', () => {
    document.querySelectorAll('.hf').forEach(x => x.classList.remove('on'));
    p.classList.add('on');
  });
});

// Toast
function showToast(msg) {
  const t = document.getElementById('toast');
  document.getElementById('toast-msg').textContent = msg;
  t.classList.add('show');
  setTimeout(() => t.classList.remove('show'), 2500);
  if(msg.includes('Payment')) setTimeout(() => goTo('s-home'), 2600);
}

// ETA countdown
let etaTimer;
function startEtaCountdown() {
  clearInterval(etaTimer);
  let mins = 8;
  let secs = 0;
  const el = document.getElementById('eta-countdown');
  const fill = document.getElementById('prog-fill');
  if(el) el.textContent = mins;
  etaTimer = setInterval(() => {
    secs--;
    if(secs < 0) { secs = 59; mins--; }
    if(mins <= 0 && secs <= 0) {
      clearInterval(etaTimer);
      if(el) el.textContent = 'Now';
      showToast('Murugan K. has arrived!');
      if(fill) fill.style.width = '100%';
      setTimeout(() => goTo('s-payment'), 2800);
      return;
    }
    if(el) el.textContent = mins;
    const pct = ((8*60 - (mins*60+secs)) / (8*60)) * 100;
    if(fill) fill.style.width = Math.min(95, pct + 30) + '%';
  }, 1000);
}

// Clock
function updateClock() {
  const now = new Date();
  const h = now.getHours().toString().padStart(2,'0');
  const m = now.getMinutes().toString().padStart(2,'0');
  const el = document.getElementById('sb-time');
  if(el) el.textContent = `${h}:${m}`;
}
updateClock();
setInterval(updateClock, 10000);
</script>
</body>
</html>

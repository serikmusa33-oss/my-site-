<!DOCTYPE html>
<html lang="ru"><head><meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>ShopKit — шаблон сайта-каталога</title>
<style>
:root{box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px);--bg:#111;--fg:#eceae4;--mut:#8d8a82;--ln:#2a2a2a;--ac:#c9b98a;--card:#181818;--btn:#eceae4;--btnt:#111}
:root[data-theme=light]{--bg:#fbf6f3;--fg:#2d2326;--mut:#8a7a7e;--ln:#ecdcd8;--ac:#c4748a;--card:#fff;--btn:#c4748a;--btnt:#fff}
html{scroll-padding-top:env(safe-area-inset-top,0px)}
*{box-sizing:border-box}body{margin:0;background:var(--bg);color:var(--fg);font:15px/1.4 system-ui,sans-serif}
.w{max-width:720px;margin:0 auto;padding:16px}
h1,h2,h3{font-family:Georgia,serif;font-weight:400;margin:0}
.logo{font:28px Georgia,serif;letter-spacing:.2em;text-transform:uppercase}.tag{color:var(--ac);font-size:11px;letter-spacing:.15em;text-transform:uppercase}
header{display:flex;justify-content:space-between;align-items:flex-end;padding-bottom:14px;border-bottom:1px solid var(--ln);margin-bottom:16px}
a{color:inherit;text-decoration:none}input,select,textarea,button{font:inherit;color:inherit}
input,select,textarea{width:100%;background:transparent;border:1px solid var(--ln);padding:12px;margin:4px 0 10px;border-radius:0}
select option{color:#000}
.btn{display:block;width:100%;text-align:center;padding:14px;background:var(--btn);color:var(--btnt);border:0;margin:8px 0;cursor:pointer}
.btn.o{background:transparent;color:var(--fg);border:1px solid var(--ln)}.btn.s{display:inline-block;width:auto;padding:6px 10px;margin:2px;font-size:13px}
.chips{display:flex;gap:8px;overflow-x:auto;padding:4px 0 12px}.chip{padding:8px 14px;border:1px solid var(--ln);white-space:nowrap;font-size:12px;letter-spacing:.1em;text-transform:uppercase;cursor:pointer}.chip.on{background:var(--btn);color:var(--btnt)}
.grid{display:grid;grid-template-columns:1fr 1fr;gap:14px}.card h3{font-size:16px;text-transform:uppercase;margin:8px 0 2px}
.ph{aspect-ratio:3/4;background:var(--card);border:1px solid var(--ln);display:flex;align-items:center;justify-content:center;font-size:40px;overflow:hidden;position:relative}.ph img{width:100%;height:100%;object-fit:cover}
.sold{position:absolute;top:8px;left:8px;background:var(--bg);padding:2px 8px;font-size:11px}
.m{color:var(--mut);font-size:13px}.price{font:34px Georgia,serif;margin:12px 0}
.kv{display:grid;grid-template-columns:1fr 1fr;gap:14px;margin:14px 0}.kv b{display:block;font:18px Georgia,serif;font-weight:400}
.sec{border-top:1px solid var(--ln);margin-top:22px;padding-top:18px}
.rv{border:1px solid var(--ln);padding:12px;margin:8px 0}.st{color:var(--ac)}
.row{display:flex;gap:8px;align-items:center;justify-content:space-between;border-bottom:1px solid var(--ln);padding:8px 0}
.tabs{display:flex;gap:6px;margin-bottom:12px}.tabs .chip{flex:1;text-align:center}
input,select,textarea,.btn,.chip,.rv,.ph{border-radius:14px}.btn{font-weight:600}
body::before{content:"";position:fixed;top:-10vw;right:-15vw;width:60vw;height:60vw;background:var(--ac);opacity:.14;filter:blur(80px);border-radius:50%;z-index:-1;pointer-events:none}
.grid{perspective:900px}.card .ph{transition:transform .25s,box-shadow .25s}.card:hover .ph{transform:translateY(-4px) rotateX(3deg);box-shadow:0 14px 30px #0006}
.hero{display:flex;align-items:center;gap:18px;padding:18px;margin-bottom:16px;border:1px solid var(--ln);border-radius:22px;background:radial-gradient(120% 120% at 0 0,color-mix(in srgb,var(--ac) 22%,transparent),transparent 60%),var(--card)}
.scene{width:110px;height:110px;flex:none;perspective:500px;transform:rotateX(var(--rx,0deg)) rotateY(var(--ry,0deg));transition:transform .
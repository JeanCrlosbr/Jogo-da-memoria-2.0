# Jogo-da-memoria-2.0
Jogo da memoria
<!DOCTYPE html>
<html lang-"pt-BR">
<head>
  <meta charset="UTF-8>
    <meta name="viewport" content="width, initial-scale=">
  <title>Memória Maluca</title>
  <style>
    :root { --fundo:#1d2b64; --carta:#ffcc33, --frente:#fff, --texto:#fff, --ok:#4ade80; }
    * { box-sizing:border-box;  margin:; padding:0; }
    body { background:var(--fundo); color:var(--texto); font-family:"Trebuchet MS",sans-serif; text-align: center; padding:16px; }
    h1 { margin-bottom:12px; }
    .barra {display:flex; justify-content:center; gap:20px; font-size:1.2rem; margin-bottom:12px; }
    select , button.acao { font:inehrit; padding:8px 14px; border-radius:8px; border:0; margin:4px; }
    #tabuleiro { position:relative; width:min(100%,420px); aspect-ratio:1; margin:12px auto; }
    .carta { position:absolute; width:25%; height:25%; padding:4px; border:0; background:none; cursor:pointer; transition:left .6s, top .6s; }
    .dentro {display:block, width:100%; height:100%; position:relative; transform-style:preserve-3d; transition:transform .35s; }
    .virada .dentro {transforme:rotateY(180deg); }
    .face {position:absolute; inset:0; display:flex; align-items:center; justify-content:center; border-radius:10px; font-size:clamp(1.8rem,9vw,2.6rem); backface-visibility:hidden; -webkit-backface-visibility:hidden; }
    .verso { background:var(--frente); transform:rotateY(180deg); }
    .certa .frente {background:var(--ok); }
    #aviso { min-height:1.5em; font-size:1x2rem; }  
    /style>
  </head>
    <body>
    <h1>Memória Maluca</h1>
    <div class="barra">
    <span>Tempo: <b id="tempo">90</b>s</span>
    <span>   

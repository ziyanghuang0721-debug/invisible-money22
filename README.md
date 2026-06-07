# invisible-money22
11
<!DOCTYPE html>
<html lang="zh-CN">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>看不见的钱 & 该不该买</title>
<style>
  :root {
    --bg:#050505;
    --primary:#FFD76A;
    --text:#fff;
    --muted:#999;
    --card:#111;
    --radius:16px;
    --shadow:0 4px 12px rgba(0,0,0,0.5);
  }
  body {
    margin:0;
    font-family:sans-serif;
    background:var(--bg);
    color:var(--text);
    display:flex;
    justify-content:center;
    padding:20px;
  }
  .container {
    max-width:640px;
    width:100%;
  }
  h1 {
    font-size:36px;
    margin-bottom:16px;
    color:var(--primary);
  }
  p { margin-bottom:24px; color:var(--muted); }
  .card {
    background:var(--card);
    padding:24px;
    border-radius:var(--radius);
    box-shadow:var(--shadow);
    margin-bottom:24px;
  }
  input {
    width:100%;
    padding:12px;
    margin-bottom:16px;
    border-radius:8px;
    border:none;
    background:#222;
    color:#fff;
    font-size:16px;
  }
  button {
    padding:14px 24px;
    background:var(--primary);
    border:none;
    border-radius:var(--radius);
    color:#000;
    font-weight:bold;
    cursor:pointer;
    font-size:16px;
    width:100%;
  }
  button:hover {
    opacity:0.9;
  }
  .result { background:#222; padding:16px; border-radius:var(--radius); margin-top:16px; }
  .result p { margin:4px 0; }
</style>
</head>
<body>
<div class="container">
  <!-- 看不见的钱 -->
  <div class="card">
    <h1>看不见的钱</h1>
    <p>你以为自己每月只花3000元？实际上很多人一年会漏掉 <strong>3万～5万元</strong>。这些钱不是大额消费，而是你根本没注意到的「看不见的钱」。</p>
  </div>

  <!-- 该不该买计算器 -->
  <div class="card">
    <h1>该不该买</h1>
    <input type="text" id="item" placeholder="商品名称，例如 iPhone">
    <input type="number" id="price" placeholder="商品价格 (元)">
    <input type="number" id="income" placeholder="税后月收入 (元)">
    <input type="number" id="savings" placeholder="存款金额 (元)">
    <input type="number" id="rate" placeholder="年化收益率 (%)" value="8">
    <button onclick="calculate()">计算是否值得买</button>
    <div class="result" id="result" style="display:none;"></div>
  </div>
</div>

<script>
function calculate() {
  const item = document.getElementById('item').value || '商品';
  const price = parseFloat(document.getElementById('price').value);
  const income = parseFloat(document.getElementById('income').value);
  const savings = parseFloat(document.getElementById('savings').value);
  const rate = parseFloat(document.getElementById('rate').value)/100;

  if(!price || !income || !savings) { alert('请完整填写所有数字'); return; }

  // 时间成本
  const hourly = income / 22 / 8;
  const hours = (price / hourly).toFixed(1);

  // 存款占比
  const ratio = ((price / savings)*100).toFixed(1);

  // 机会成本 10年
  const future = (price * Math.pow(1+rate,10)).toFixed(2);

  // 消费评分
  let score = 100 - ratio*2 - hours*0.3;
  if(score<0) score=0;
  else if(score>100) score=100;

  let advice='';
  if(ratio>15 || hours>100) advice='不建议购买';
  else if(ratio>5 || hours>50) advice='谨慎购买';
  else advice='可以购买';

  const html = `
    <p><strong>商品:</strong> ${item}</p>
    <p><strong>工作时长:</strong> ${hours} 小时</p>
    <p><strong>占总存款比例:</strong> ${ratio}%</p>
    <p><strong>10年后机会成本:</strong> ¥${future}</p>
    <p><strong>消费评分:</strong> ${score.toFixed(0)} 分</p>
    <p><strong>AI建议:</strong> ${advice}</p>
  `;
  const res = document.getElementById('result');
  res.style.display='block';
  res.innerHTML = html;
}
</script>
</body>
</html>

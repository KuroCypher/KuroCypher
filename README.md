<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>KuroCypher</title>

<style>
*{
    margin:0;
    padding:0;
    box-sizing:border-box;
    font-family:Consolas, monospace;
}

body{
    background:#0d1117;
    color:#e6edf3;
    display:flex;
    justify-content:center;
    align-items:center;
    min-height:100vh;
    overflow:hidden;
}

/* Animated Grid */
body::before{
    content:"";
    position:fixed;
    inset:0;
    background:
        linear-gradient(rgba(185,28,28,.08) 1px,transparent 1px),
        linear-gradient(90deg,rgba(185,28,28,.08) 1px,transparent 1px);
    background-size:35px 35px;
    animation:gridMove 10s linear infinite;
}

@keyframes gridMove{
    from{transform:translateY(0);}
    to{transform:translateY(35px);}
}

/* Terminal */
.terminal{
    width:min(900px,92%);
    background:#161b22;
    border:1px solid #30363d;
    border-radius:12px;
    overflow:hidden;
    box-shadow:0 20px 50px rgba(0,0,0,.45);
    animation:float 5s ease-in-out infinite;
    position:relative;
    z-index:10;
}

@keyframes float{
    50%{transform:translateY(-6px);}
}

.bar{
    height:42px;
    background:#21262d;
    display:flex;
    align-items:center;
    padding:0 15px;
}

.dot{
    width:12px;
    height:12px;
    border-radius:50%;
    margin-right:8px;
}

.r{background:#b91c1c;}
.y{background:#d97706;}
.g{background:#16a34a;}

.content{
    padding:35px;
}

.name{
    color:#ef4444;
    font-size:34px;
    font-weight:bold;
}

.type{
    margin-top:10px;
    color:#f87171;
    overflow:hidden;
    white-space:nowrap;
    border-right:2px solid #ef4444;
    width:0;
    animation:type 4s steps(40,end) forwards,
    blink .8s infinite;
}

@keyframes type{
    to{width:100%;}
}

@keyframes blink{
    50%{border-color:transparent;}
}

pre{
    margin-top:25px;
    color:#d1d5db;
    line-height:1.9;
    font-size:15px;
    white-space:pre-wrap;
}

.red{
    color:#ef4444;
    font-weight:bold;
}

.footer{
    margin-top:25px;
    color:#8b949e;
    border-top:1px solid #30363d;
    padding-top:15px;
}
</style>

</head>
<body>

<div class="terminal">

<div class="bar">
<div class="dot r"></div>
<div class="dot y"></div>
<div class="dot g"></div>
</div>

<div class="content">

<div class="name">KuroCypher</div>

<div class="type">
Building free & open-source projects...
</div>

<pre>
$ whoami

Name      : KuroCypher
Status    : Online
Role      : Open Source Developer
Mission   : Build cool shit.

────────────────────────────────────────

If you're here to <span class="red">steal my code</span>...

Go ahead.

That's the whole damn point of
<span class="red">Open Source.</span>

Fork it.
Break it.
Fix it.
Improve it.
Ship it.

I don't sell code.

I publish it.

No fake premium <span class="red">bullshit.</span>

Knowledge should be free.

Found a bug?

Don't <span class="red">bitch</span> about it.

Open an Issue.
Submit a Pull Request.

Be useful.

If my project saved your ass...

Drop a ⭐.

────────────────────────────────────────

while(alive){
    code();
    learn();
    share();
    repeat();
}

Happy Hacking.
</pre>

<div class="footer">
© 2026 KuroCypher • Free Software • Open Source
</div>

</div>

</div>

</body>
</html>

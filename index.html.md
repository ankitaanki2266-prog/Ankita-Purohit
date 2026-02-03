# index.html  
#   
<!DOCTYPE html>  
<html lang="en">  
<head>  
<meta charset="UTF-8">  
<title>Valentine   
![AD_4nXe6XzL65I7VskuR17h7Z1aaFLdRVV_0aKq6Xg3SgkuBv-CVggrlyroiiFaQ9KsIHyZX2Q0rTTa-iEYf4clEi_ajE278HWsZ3C-B-JzWCrBtnQQq9kmB74Exo6GKfxfn_FqqTo7x2OqgaJ-6X6VbrkE=s320.png](Attachments/C71EAAF8-B546-4E7A-8237-D989467D35E4.png)  
</title>  
<meta name="viewport" content="width=device-width, initial-scale=1.0">  
<style>  
body {  
margin: 0;  
height: 100vh;  
background: linear-gradient(135deg, #ff9a9e, #fad0c4);  
display: flex;  
justify-content: center;  
align-items: center;  
font-family: Arial, sans-serif;  
overflow: hidden;  
}  
.card {  
background: white;  
padding: 30px;  
border-radius: 20px;  
text-align: center;  
box-shadow: 0 10px 30px rgba(0,0,0,0.2);  
width: 90%;  
max-width: 350px;  
position: relative;  
}  
h1 {  
color: #ff4d6d;  
margin-bottom: 25px;  
}  
button {  
padding: 12px 25px;  
font-size: 16px;  
border: none;  
border-radius: 25px;  
cursor: pointer;  
}  
.yes {  
background: #ff4d6d;  
color: white;  
}  
.no {  
background: #ddd;  
position: absolute;  
left: 20px;  
top: 120px;  
}  
</style>  
</head>  
<body>  
  
<div class="card">  
<h1>  
![AD_4nXeVYk8i8wsdV94WXJBJpmrVQ3vI0yR9-R2rvVva_QX66D0hV_VmLdVZpWF4Da55bmsW1an0DpKU34o-MeHSEK0Bnoo-C-YmZYvAIAPNkU3Wp9CPT8HLe9zPYy4JYJNGME3dm_L4_CCiBoAd8RxhKYcI=s320.png](Attachments/E50E9684-E6A2-419B-B06C-BE8DF389B200.png)  
 yourname, will you be my Valentine?   
![AD_4nXf1hWR8XOzkMGJ6OCpmacvKZfKWlI5cGhrN4QulvQJFSSrXaY4Ysvl1zK9c2AWfTkYcs-QTw2S9awwc8mJZysGVR69uLUJDPtcaK70iqfg6ijgtIXQSz1MH6J94sgeR6Kj1ALqTN_yRaXUfA_DKga3H=s320.png](Attachments/56AB5163-94C5-4E47-B0B9-08FDB0161F51.png)  
</h1>  
<button class="yes" onclick="yesClick()">Yes   
![AD_4nXdSB0XTobuowRRSE37L-HcxfPviKDM-KzDX--6ynqVBEcQwVJxN8gSnx9Jz1w8GmGjkTNwXLeQIPSQXHSLiB1EW1FcZ0OtAMVXbOmCn084M10hMeb6NR7cpaTfX8t_da7BuMr2Yb2mYxl247yKyhPA-=s320.png](Attachments/6E32EA53-8AB4-4EA6-945D-25F058DBA973.png)  
</button>  
<button class="no" id="noBtn">No   
![AD_4nXeh34BfL66zKQnqGzsaJSNJU_LKP0gEzfCXFwo1D_PNDgwZ58-bI7WrfKFy1aYKj4MTLss-JgXE_hxi88PTVwZJgC9dRXKsGNB_pIzHcyZb6fENycpuAm0QJc3kHCGJqg4dPtLdmZkbHsmSKAv2MXoH=s320.png](Attachments/BE535DE8-8E6B-4CA5-A7DA-5CCEEE2F3521.png)  
</button>  
</div>  
  
<script>  
const noBtn = document.getElementById("noBtn");  
const card = document.querySelector(".card");  
  
function randomMove() {  
const maxX = card.clientWidth - noBtn.offsetWidth;  
const maxY = card.clientHeight - noBtn.offsetHeight;  
  
const x = Math.random() * maxX;  
const y = Math.random() * maxY;  
  
noBtn.style.left = x + "px";  
noBtn.style.top = y + "px";  
}  
  
// No button keeps moving  
setInterval(randomMove, 700);  
  
function yesClick() {  
document.body.innerHTML = `  
<div style="  
display:flex;  
flex-direction:column;  
justify-content:center;  
align-items:center;  
height:100vh;  
background:#ff9a9e;  
color:white;  
text-align:center;  
padding:20px;  
">  
<h1>  
![AD_4nXco1p35U65kmo6J5XMeYUuBJY2E_zQ0NhOcjNt6f91dyXI6WrN_QCvd-Y0L_0SH62OidO2KCQ6tphhbuuqD2ghY1DrF3omfiExiyvu6BXzVCb6C_C0N4eBLjYRq54_se5hVRQeRpwSkBT0j9iga10s=s320.png](Attachments/A5080C93-8A27-4BA2-882B-7096929EFC64.png)  
 Yayyy yourname! I knew it   
![AD_4nXcKAfS48gexxzBwDJjw8dPrUJs2RhXbo13DHASS-4ykg54W3jtnxGK5s-mmHYcoOKzx5gkPobL_nQUNq6Uaty3hpVvO8PWD_1EupJaiRbsI_WvX7kYwRxY2ru185OCXeqgoxyAU8Qzd7xjVPE9IpCou=s320.png](Attachments/CD31B36A-0693-45A2-B325-368D71456EF4.png)  
![AD_4nXeXBY0PiXh0n5srwZEh6Myv8JnyTziupySmAWUO2poxOQx-Ywlp1j-rSwyprsaFBiqb9yrJxsFKiCG4I5RgFYncMyKx87rFE0sRyGv8JGk5010wCmEwySA2wmJunExjpjVB8_sBr3qfVgSayLS_pZWg=s320.png](Attachments/143717A0-B0C9-41AA-87D9-1659048A0B56.png)  
</h1>  
<img  
src="++[https://media.giphy.com/media/3oriO0OEd9QIDdllqo/giphy.gif](https://www.google.com/url?q=https://media.giphy.com/media/3oriO0OEd9QIDdllqo/giphy.gif&sa=D&source=editors&ust=1770102381718592&usg=AOvVaw1z03cqotRlGWsUnv0609Qn)++"  
alt="Dancing girl"  
style="width:250px; margin-top:20px; border-radius:20px;"  
>  
</div>`;  
}  
</script>  
  
</body>  
</html>  

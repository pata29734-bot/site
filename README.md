<div class="slider-box">
    <button onclick="prev()">❮</button>

    <img id="slide" src="img1.jpg">

    <button onclick="next()">❯</button>
</div>

<script>
const images = ['img1.jpg','img2.jpg','img3.jpg'];
let current = 0;

function next(){
    current = (current + 1) % images.length;
    document.getElementById('slide').src = images[current];
}

function prev(){
    current = (current - 1 + images.length) % images.length;
    document.getElementById('slide').src = images[current];
}
</script>

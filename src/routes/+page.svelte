<script lang="ts">
	import { Canvas } from '@threlte/core';
	import Scene from './Scene.svelte'
    
    let count = $state(14);

    function increment(){
        count++
    }
</script>

<div class="mx-10 mt-3"> 
    <h1 class="text-6xl/17 title-regular "> 
        Nokk en <br> 
        <p class="title-bold text-brown">Portfolio</p>
    </h1>

    <p class="handwriting-regular mb-20 text-sm">Av Andre Hansen</p>

    <div class="istok_web-regular mb-25 text-sm">
        <p>Gratulerer! du er besøkende</p> 
        
        <article>
            <p class="float-left">nummer:</p>
            <p class="float-left text-6xl/12 rotate-4 title-medium pl-1.5 text-brown-light"
            >
                {count}
            </p>
        </article>
    </div>

    <div class="istok_web-regular text-sm mb-10">
        <p>har ingenting å vise...</p>
        <p>Nyt denne kuven en så lenge</p>
    </div>


    <div class="h-70 bg-black">
        <Canvas>
            <Scene />
        </Canvas>
    </div>

</div>

<button class="drop-shadow-lg absolute right-[7%] mb-6 bottom-0 py-5 px-7 bg-white rounded-full text-sm">Kult, bare ta meg til spillet</button>



<style>
    .title-bold {
        font-family: 'Gupter-Bold', serif;
    }
    
    .title-regular {
        font-family: 'Gupter-Regular', serif;
    }

    .title-medium {
        font-family: 'Gupter-Medium', serif;
    }
</style>
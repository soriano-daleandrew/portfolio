<script setup lang="ts">
  import { color } from '@/theme/palette';
  import { ref, onMounted } from 'vue';

  const activeSection = ref('PROFILE');

  const sections = [
    'PROFILE',
    'ABOUT',
    'PROJECTS',
  ]

  function scroll(section: string) {
    document.getElementById(section)?.scrollIntoView({
      behavior: 'smooth'
    })
  }

  onMounted(() => {
    const observer = new IntersectionObserver(
      (entries) => {
        entries.forEach((entry) => {
          if (entry.isIntersecting) {
            activeSection.value = entry.target.id
          }
        })
      },
      {
        threshold: 0.5
      }
    )

    sections.forEach((section) => {
      const area = document.getElementById(section);
      if (area) observer.observe(area);
    })
  })
</script>

<template>
  <!-- Nav Bar -->
  <div :style="{color: color.offWhite,}"
    class="fixed top-0 w-full bg-transparent px-8 py-4 flex items-center justify-between z-20"
  >
    <div class="flex items-center" :style="{width: '107.21px', height: '38px'}">
      <div class="relative h-9 aspect-square">
        <img src="/logos/ds.svg" alt="" class="absolute w-full h-full top-0 left-0">
      </div>
    </div>

    <!-- Nav Buttons -->
    <div class="flex justify-center gap-4">
      <button v-for="section in sections" :key="section" @click="scroll(section)"
        class="text-xs bg-none border-0 px-2 py-0"
      >
        <p  class="px-0 py-2"
          :style="{
            color: color.offWhite,
            borderBottom: activeSection === section
            ? `solid 2px ${color.neonLavender}`
            : 'solid 2px transparent',
          }"
        >
          {{ section }}
        </p>
      </button>
    </div>

    <button class="text-sm pl-4 pr-3 py-2 grid grid-cols-[min-content_auto] gap-1 rounded-sm"
      :style="{border: `solid 1px ${color.darkIndigo}`,}"
    >
      <p>RESUME</p>
      <div class="relative w-fit h-full aspect-square">
        <img src="/icons/download.svg" alt=""
          class="absolute w-auto h-full block top-0 left-0 p-0.75"
        >
      </div>
    </button>
  </div>

  <!-- PROFILE -->
  <section id="PROFILE" :style="{color: color.offWhite,}"
    class="min-h-screen bg-top bg-no-repeat bg-size-[100%_auto] grid grid-rows-[1fr_100px]"
    style="background-image: url('/images/cyberpunk.svg')"
  >
    <div class="h-full grid grid-cols-[40%_1fr] items-end">
      <div class="relative h-[calc(100%-70px)] w-full grid grid-rows-[repeat(3,min-content)_1fr_min-content_50px] gap-2 p-[32px_32px_0_64px]">
        <div class="absolute top-0 left-8 w-0.5 h-full"
          :style="{
            backgroundImage: `linear-gradient(to bottom,
              transparent 10%,
              ${color.darkIndigo},
              transparent 90%
            )`
          }"
        >
        </div>

        <div class="w-full flex items-center justify-start gap-4">
          <div class="w-8 h-px" :style="{backgroundColor: color.dustPurple,}"></div>
          <p class="text-xs whitespace-nowrap" :style="{color: color.neonLavender,}">
            WELCOME TO MY PORTFOLIO
          </p>
        </div>

        <div class="w-min flex flex-col">
          <p class="text-9xl font-semibold tracking-wider">
            DALE
          </p>

          <div class="flex justify-between text-5xl font-semibold" :style="{color: color.neonLavender,}">
            <p>S</p>
            <p>O</p>
            <p>R</p>
            <p>I</p>
            <p>A</p>
            <p>N</p>
            <p>0</p>
          </div>
        </div>

        <p class="text-xl font-semibold" :style="{color: color.darkIndigo, fontFamily: 'Noto Serif JP',}">
          ソリアーノ・デール
        </p>

        <div class="w-full flex flex-col items-start justify-center gap-1" :style="{fontFamily: 'Noto Serif JP',}">
          <p class="text-xl">
            Turning <span :style="{color: color.neonLavender,}">imagination</span> into<br>interactive <span :style="{color: color.neonLavender,}">experiences</span>.
          </p>

          <p class="text-base" :style="{color: color.mutedGray,}">
            Inspired by the feeling of late-night city lights, quiet soundtracks, and unforgettable stories — I build digital experiences that aim to capture the same emotion.
          </p>
        </div>

        <div class="flex items-center py-4">
          <button class="w-fit h-12">
            <img src="/panels/button-view-projects.svg" alt="" @click="scroll('PROJECTS')" class="w-auto h-full block">
          </button>
        </div>

        <div class="relative w-full h-full">
          <div class="absolute top-0 left-0 w-full h-full flex gap-2 pb-4">
            <div class="w-fit h-full">
              <img src="/panels/button-facebook.svg" alt="" class="w-auto h-full block">
            </div>
            <div class="w-fit h-full">
              <img src="/panels/button-linkedin.svg" alt="" class="w-auto h-full block">
            </div>
            <div class="w-fit h-full">
              <img src="/panels/button-github.svg" alt="" class="w-auto h-full block">
            </div>
          </div>
        </div>
      </div>

      <div class="relative h-[calc(100%-70px)]">
        <div class="absolute top-0 left-0 w-full h-[calc(100%+100px)]">
          <div class="relative w-full h-full">
            <img src="/images/anime.svg" alt="" class="absolute inset-0 w-full h-full object-contain">
          </div>
        </div>
      </div>
    </div>

    <div class="h-full inset-x-0 bottom-0 bg-linear-to-b from-transparent via-black/50 to-black pointer-events-none z-10"></div>
  </section>

  <section id="ABOUT" :style="{color: color.offWhite,}" class="bg-black pt-17.5">
    <div class="w-full h-full pt-0 p-4">
      <div class="w-full h-full bg-center bg-no-repeat bg-size-[100%_100%]"
        style="background-image: url('/panels/container-about.svg#svgView(preserveAspectRatio(none))')"
      >
        <div class="w-full h-full grid grid-cols-[20%_1fr]">
          <div class="pt-16 pb-14 px-6">
            <div class="relative w-full h-full">
              <div class="absolute top-0 left-0 w-full h-full border [mask:linear-gradient(to_bottom,black_90%,transparent_100%)]"
                :style="{border: `solid 1px ${color.neonLavender}`, backgroundColor: color.darkIndigo, opacity: 0.2}"
              >
              </div>

              <div class="w-full h-full flex flex-col">
                <div class="relative w-full aspect-square">
                  <img src="/images/anime-avatar.svg" alt="" class="absolute w-full top-0 left-0 p-4">
                  <img src="/panels/container-avatar.svg" alt="" class="absolute w-full top-0 left-0 p-4">
                </div>

                <p class="text-2xl font-extrabold tracking-wider px-6"
                  :style="{color: color.neonLavender}"
                >
                  DALE
                </p>
                <p class="text-sm font-medium tracking-wider px-6">
                  WEB DEVELOPER
                </p>

                <div class="grid grid-rows-4 grid-cols-2 p-4">
                  <div :style="{borderColor: color.neonLavender + 33}"
                    class="border-t-2 border-l-2 flex items-center"
                  >
                    <div class="relative h-full aspect-square">
                      <img src="/icons/status.svg" alt="" class="absolute top-0 left-0 h-full p-1">
                    </div>
                    <p class="text-xs font-light tracking-wider p-1 pl-0"
                      :style="{color: color.neonLavender}"
                    >
                      STATUS
                    </p>
                  </div>
                  <div :style="{borderColor: color.neonLavender + 33}"
                    class="border-t-2 border-l-2 border-r-2 flex items-center"
                  >
                    <div class="w-4 aspect-square p-1">
                      <div class="w-full aspect-square rounded-full" :style="{backgroundColor: '#10F8C2'}"></div>
                    </div>

                    <p class="text-xs font-light tracking-wider p-1 pl-0">
                      ONLINE
                    </p>
                  </div>
                  <div :style="{borderColor: color.neonLavender + 33}"
                    class="border-t-2 border-l-2 flex items-center"
                  >
                    <div class="relative h-full aspect-square">
                      <img src="/icons/role.svg" alt="" class="absolute top-0 left-0 h-full p-1">
                    </div>
                    <p class="text-xs font-light tracking-wider p-1 pl-0"
                      :style="{color: color.neonLavender}"
                    >
                      ROLE
                    </p>
                  </div>
                  <div :style="{borderColor: color.neonLavender + 33}"
                    class="border-t-2 border-l-2 border-r-2 flex items-center"
                  >
                    <p class="text-xs font-light tracking-wider p-1">
                      FRONTEND
                    </p>
                  </div>
                  <div :style="{borderColor: color.neonLavender + 33}"
                    class="border-t-2 border-l-2 flex items-center"
                  >
                    <div class="relative h-full aspect-square">
                      <img src="/icons/lvl.svg" alt="" class="absolute top-0 left-0 h-full p-1">
                    </div>
                    <p class="text-xs font-light tracking-wider p-1 pl-0"
                      :style="{color: color.neonLavender}"
                    >
                      LVL
                    </p>
                  </div>
                  <div :style="{borderColor: color.neonLavender + 33}"
                    class="border-t-2 border-l-2 border-r-2 flex items-center"
                  >
                    <p class="text-xs font-light tracking-wider p-1">
                      25
                    </p>
                  </div>
                  <div :style="{borderColor: color.neonLavender + 33}"
                    class="border-2 border-r-0 flex items-center"
                  >
                    <div class="relative h-full aspect-square">
                      <img src="/icons/exp.svg" alt="" class="absolute top-0 left-0 h-full p-1">
                    </div>
                    <p class="text-xs font-light tracking-wider p-1 pl-0"
                      :style="{color: color.neonLavender}"
                    >
                      EXP
                    </p>
                  </div>
                  <div :style="{borderColor: color.neonLavender + 33}"
                    class="border-2 flex items-center"
                  >
                    <p class="text-xs font-light tracking-wider p-1">
                      0 YEARS
                    </p>
                  </div>
                </div>
              </div>
            </div>
          </div>

          <div class="grid grid-rows-[min-content_1fr] pt-[calc(2.8%+16px)] gap-1 pr-4 pb-[calc(3.4%+16px)]">
            <div class="h-full grid grid-cols-[1fr_40%] gap-1">
              <div class="relative w-full h-full">
                <div class="w-[80%] h-full flex flex-col gap-2 p-4">
                  <div class="flex">
                    <div class="relative h-full aspect-square">
                      <img src="/panels/bullet-square.svg" alt="" class="absolute top-0 left-0 h-full py-1">
                    </div>

                    <p class="text-sm font-medium tracking-wider">
                      INTRODUCTION
                    </p>

                    <div class="relative w-full">
                      <div class="absolute w-fit h-full">
                        <img src="/panels/section-marker.svg" alt="" class="w-auto h-full block px-4 py-1 opacity-30">
                      </div>
                    </div>
                  </div>

                  <p class="text-xs font-light tracking-[15%]">
                    I'm Dale, a developer who enjoys turning ideas into interactive experiences.
                    What began as curiosity became a passion for creating clean, functional, and
                    meaningful digital solutions.<br>
                    <br>
                    Each project is a new challenge, each problem a new opportunity to grow.
                    Whether it's designing user interfaces, building applications, or learning
                    new technologies, I approach every task with the same mindset: keep improving
                    and never stop leveling up.<br>
                    <br>
                    My journey as a developer is still unfolding—welcome to the next chapter.
                  </p>
                </div>
                <div class="absolute h-4 aspect-square top-4 right-4 border-t-2 border-r-2" :style="{borderColor: color.neonLavender}"></div>
                <div class="absolute h-4 aspect-square bottom-4 right-4 border-b-2 border-r-2" :style="{borderColor: color.neonLavender}"></div>
              </div>

              <div class="relative flex flex-col gap-2 p-4">
                <div class="absolute top-0 left-0 w-full h-full border"
                  :style="{border: `solid 1px ${color.neonLavender}`, backgroundColor: color.darkIndigo, opacity: 0.2}"
                >
                </div>

                <div class="flex">
                  <div class="relative h-full aspect-square">
                    <img src="/panels/bullet-square.svg" alt="" class="absolute top-0 left-0 h-full py-1">
                  </div>

                  <p class="text-sm font-medium tracking-wider">
                    STATISTICS
                  </p>

                  <div class="relative w-full">
                    <div class="absolute w-fit h-full">
                      <img src="/panels/section-marker.svg" alt="" class="w-auto h-full block px-4 py-1 opacity-30">
                    </div>
                  </div>
                </div>

                <div class="h-full flex flex-col justify-between">
                  <div class="grid grid-cols-[min-content_1fr_1fr_40px] items-center gap-1 p-1">
                    <div class="relative h-full aspect-square">
                      <img src="/icons/coding.svg" alt="" class="absolute top-0 left-0 h-full">
                    </div>
                    <p class="text-xs font-light tracking-[15%] p-0.5">
                      CODING
                    </p>
                    <div class="h-full grid grid-cols-10 gap-px py-1">
                      <div class="h-full border"
                        :style="{borderColor: color.neonLavender, backgroundColor: color.neonLavender}"
                      >
                      </div>
                      <div class="h-full border"
                        :style="{borderColor: color.neonLavender, backgroundColor: color.neonLavender}"
                      >
                      </div>
                      <div class="h-full border"
                        :style="{borderColor: color.neonLavender, backgroundColor: color.neonLavender}"
                      >
                      </div>
                      <div class="h-full border"
                        :style="{borderColor: color.neonLavender, backgroundColor: color.neonLavender}"
                      >
                      </div>
                      <div class="h-full border"
                        :style="{borderColor: color.neonLavender, backgroundColor: color.neonLavender}"
                      >
                      </div>
                      <div class="h-full border"
                        :style="{borderColor: color.neonLavender, backgroundColor: color.neonLavender}"
                      >
                      </div>
                      <div class="h-full border"
                        :style="{borderColor: color.neonLavender, backgroundColor: color.neonLavender}"
                      >
                      </div>
                      <div class="h-full border"
                        :style="{borderColor: color.neonLavender, backgroundColor: color.neonLavender}"
                      >
                      </div>
                      <div class="h-full border"
                        :style="{borderColor: color.neonLavender, backgroundColor: color.neonLavender}"
                      >
                      </div>
                      <div class="h-full border"
                        :style="{borderColor: color.neonLavender, backgroundColor: 'transparent'}"
                      >
                      </div>

                    </div>
                    <p class="text-xs font-light tracking-[15%] text-center p-0.5">
                      95%
                    </p>
                  </div>
                  <div class="grid grid-cols-[min-content_1fr_1fr_40px] items-center gap-1 p-1">
                    <div class="relative h-full aspect-square">
                      <img src="/icons/creativity.svg" alt="" class="absolute top-0 left-0 h-full">
                    </div>
                    <p class="text-xs font-light tracking-[15%] p-0.5">
                      CREATIVITY
                    </p>
                    <div class="h-full grid grid-cols-10 gap-px py-1">
                      <div class="h-full border"
                        :style="{borderColor: color.neonLavender, backgroundColor: color.neonLavender}"
                      >
                      </div>
                      <div class="h-full border"
                        :style="{borderColor: color.neonLavender, backgroundColor: color.neonLavender}"
                      >
                      </div>
                      <div class="h-full border"
                        :style="{borderColor: color.neonLavender, backgroundColor: color.neonLavender}"
                      >
                      </div>
                      <div class="h-full border"
                        :style="{borderColor: color.neonLavender, backgroundColor: color.neonLavender}"
                      >
                      </div>
                      <div class="h-full border"
                        :style="{borderColor: color.neonLavender, backgroundColor: color.neonLavender}"
                      >
                      </div>
                      <div class="h-full border"
                        :style="{borderColor: color.neonLavender, backgroundColor: color.neonLavender}"
                      >
                      </div>
                      <div class="h-full border"
                        :style="{borderColor: color.neonLavender, backgroundColor: color.neonLavender}"
                      >
                      </div>
                      <div class="h-full border"
                        :style="{borderColor: color.neonLavender, backgroundColor: color.neonLavender}"
                      >
                      </div>
                      <div class="h-full border"
                        :style="{borderColor: color.neonLavender, backgroundColor: 'transparent'}"
                      >
                      </div>
                      <div class="h-full border"
                        :style="{borderColor: color.neonLavender, backgroundColor: 'transparent'}"
                      >
                      </div>

                    </div>
                    <p class="text-xs font-light tracking-[15%] text-center p-0.5">
                      85%
                    </p>
                  </div>
                  <div class="grid grid-cols-[min-content_1fr_1fr_40px] items-center gap-1 p-1">
                    <div class="relative h-full aspect-square">
                      <img src="/icons/adaptability.svg" alt="" class="absolute top-0 left-0 h-full">
                    </div>
                    <p class="text-xs font-light tracking-[15%] p-0.5">
                      ADAPTABILITY
                    </p>
                    <div class="h-full grid grid-cols-10 gap-px py-1">
                      <div class="h-full border"
                        :style="{borderColor: color.neonLavender, backgroundColor: color.neonLavender}"
                      >
                      </div>
                      <div class="h-full border"
                        :style="{borderColor: color.neonLavender, backgroundColor: color.neonLavender}"
                      >
                      </div>
                      <div class="h-full border"
                        :style="{borderColor: color.neonLavender, backgroundColor: color.neonLavender}"
                      >
                      </div>
                      <div class="h-full border"
                        :style="{borderColor: color.neonLavender, backgroundColor: color.neonLavender}"
                      >
                      </div>
                      <div class="h-full border"
                        :style="{borderColor: color.neonLavender, backgroundColor: color.neonLavender}"
                      >
                      </div>
                      <div class="h-full border"
                        :style="{borderColor: color.neonLavender, backgroundColor: color.neonLavender}"
                      >
                      </div>
                      <div class="h-full border"
                        :style="{borderColor: color.neonLavender, backgroundColor: color.neonLavender}"
                      >
                      </div>
                      <div class="h-full border"
                        :style="{borderColor: color.neonLavender, backgroundColor: color.neonLavender}"
                      >
                      </div>
                      <div class="h-full border"
                        :style="{borderColor: color.neonLavender, backgroundColor: color.neonLavender}"
                      >
                      </div>
                      <div class="h-full border"
                        :style="{borderColor: color.neonLavender, backgroundColor: 'transparent'}"
                      >
                      </div>

                    </div>
                    <p class="text-xs font-light tracking-[15%] text-center p-0.5">
                      90%
                    </p>
                  </div>
                  <div class="grid grid-cols-[min-content_1fr_1fr_40px] items-center gap-1 p-1">
                    <div class="relative h-full aspect-square">
                      <img src="/icons/teamwork.svg" alt="" class="absolute top-0 left-0 h-full">
                    </div>
                    <p class="text-xs font-light tracking-[15%] p-0.5">
                      TEAMWORK
                    </p>
                    <div class="h-full grid grid-cols-10 gap-px py-1">
                      <div class="h-full border"
                        :style="{borderColor: color.neonLavender, backgroundColor: color.neonLavender}"
                      >
                      </div>
                      <div class="h-full border"
                        :style="{borderColor: color.neonLavender, backgroundColor: color.neonLavender}"
                      >
                      </div>
                      <div class="h-full border"
                        :style="{borderColor: color.neonLavender, backgroundColor: color.neonLavender}"
                      >
                      </div>
                      <div class="h-full border"
                        :style="{borderColor: color.neonLavender, backgroundColor: color.neonLavender}"
                      >
                      </div>
                      <div class="h-full border"
                        :style="{borderColor: color.neonLavender, backgroundColor: color.neonLavender}"
                      >
                      </div>
                      <div class="h-full border"
                        :style="{borderColor: color.neonLavender, backgroundColor: color.neonLavender}"
                      >
                      </div>
                      <div class="h-full border"
                        :style="{borderColor: color.neonLavender, backgroundColor: color.neonLavender}"
                      >
                      </div>
                      <div class="h-full border"
                        :style="{borderColor: color.neonLavender, backgroundColor: 'transparent'}"
                      >
                      </div>
                      <div class="h-full border"
                        :style="{borderColor: color.neonLavender, backgroundColor: 'transparent'}"
                      >
                      </div>
                      <div class="h-full border"
                        :style="{borderColor: color.neonLavender, backgroundColor: 'transparent'}"
                      >
                      </div>

                    </div>
                    <p class="text-xs font-light tracking-[15%] text-center p-0.5">
                      75%
                    </p>
                  </div>
                  <div class="grid grid-cols-[min-content_1fr_1fr_40px] items-center gap-1 p-1">
                    <div class="relative h-full aspect-square">
                      <img src="/icons/optimization.svg" alt="" class="absolute top-0 left-0 h-full">
                    </div>
                    <p class="text-xs font-light tracking-[15%] p-0.5">
                      OPTIMIZATION
                    </p>
                    <div class="h-full grid grid-cols-10 gap-px py-1">
                      <div class="h-full border"
                        :style="{borderColor: color.neonLavender, backgroundColor: color.neonLavender}"
                      >
                      </div>
                      <div class="h-full border"
                        :style="{borderColor: color.neonLavender, backgroundColor: color.neonLavender}"
                      >
                      </div>
                      <div class="h-full border"
                        :style="{borderColor: color.neonLavender, backgroundColor: color.neonLavender}"
                      >
                      </div>
                      <div class="h-full border"
                        :style="{borderColor: color.neonLavender, backgroundColor: color.neonLavender}"
                      >
                      </div>
                      <div class="h-full border"
                        :style="{borderColor: color.neonLavender, backgroundColor: color.neonLavender}"
                      >
                      </div>
                      <div class="h-full border"
                        :style="{borderColor: color.neonLavender, backgroundColor: color.neonLavender}"
                      >
                      </div>
                      <div class="h-full border"
                        :style="{borderColor: color.neonLavender, backgroundColor: color.neonLavender}"
                      >
                      </div>
                      <div class="h-full border"
                        :style="{borderColor: color.neonLavender, backgroundColor: color.neonLavender}"
                      >
                      </div>
                      <div class="h-full border"
                        :style="{borderColor: color.neonLavender, backgroundColor: color.neonLavender}"
                      >
                      </div>
                      <div class="h-full border"
                        :style="{borderColor: color.neonLavender, backgroundColor: 'transparent'}"
                      >
                      </div>

                    </div>
                    <p class="text-xs font-light tracking-[15%] text-center p-0.5">
                      99%
                    </p>
                  </div>
                  <div class="grid grid-cols-[min-content_1fr_1fr_40px] items-center gap-1 p-1">
                    <div class="relative h-full aspect-square">
                      <img src="/icons/overthinking.svg" alt="" class="absolute top-0 left-0 h-full">
                    </div>
                    <p class="text-xs font-light tracking-[15%] p-0.5">
                      OVERTHINKING
                    </p>
                    <div class="h-full grid grid-cols-10 gap-px py-1">
                      <div class="h-full border"
                        :style="{borderColor: color.neonLavender, backgroundColor: color.neonLavender}"
                      >
                      </div>
                      <div class="h-full border"
                        :style="{borderColor: color.neonLavender, backgroundColor: color.neonLavender}"
                      >
                      </div>
                      <div class="h-full border"
                        :style="{borderColor: color.neonLavender, backgroundColor: color.neonLavender}"
                      >
                      </div>
                      <div class="h-full border"
                        :style="{borderColor: color.neonLavender, backgroundColor: color.neonLavender}"
                      >
                      </div>
                      <div class="h-full border"
                        :style="{borderColor: color.neonLavender, backgroundColor: color.neonLavender}"
                      >
                      </div>
                      <div class="h-full border"
                        :style="{borderColor: color.neonLavender, backgroundColor: color.neonLavender}"
                      >
                      </div>
                      <div class="h-full border"
                        :style="{borderColor: color.neonLavender, backgroundColor: color.neonLavender}"
                      >
                      </div>
                      <div class="h-full border"
                        :style="{borderColor: color.neonLavender, backgroundColor: color.neonLavender}"
                      >
                      </div>
                      <div class="h-full border"
                        :style="{borderColor: color.neonLavender, backgroundColor: color.neonLavender}"
                      >
                      </div>
                      <div class="h-full border"
                        :style="{borderColor: color.neonLavender, backgroundColor: 'transparent'}"
                      >
                      </div>

                    </div>
                    <p class="text-xs font-light tracking-[15%] text-center p-0.5">
                      99%
                    </p>
                  </div>
                </div>
              </div>
            </div>

            <div class="grid grid-cols-[40%_1fr] gap-1">
              <div class="grid grid-rows-[repeat(2,1fr)] gap-1">
                <div class="relative flex flex-col gap-2 p-4">
                  <div class="absolute top-0 left-0 w-full h-full border"
                    :style="{border: `solid 1px ${color.neonLavender}`, backgroundColor: color.darkIndigo, opacity: 0.2}"
                  >
                  </div>

                  <div class="flex">
                    <div class="relative h-full aspect-square">
                      <img src="/panels/bullet-square.svg" alt="" class="absolute top-0 left-0 h-full py-1">
                    </div>

                    <p class="text-sm font-medium tracking-wider whitespace-nowrap">
                      WORK HISTORY
                    </p>

                    <div class="relative w-full">
                      <div class="absolute w-fit h-full">
                        <img src="/panels/section-marker.svg" alt="" class="w-auto h-full block px-4 py-1 opacity-30">
                      </div>
                    </div>
                  </div>

                  <div>
                    <p class="text-xs font-light tracking-[15%]">
                      <span :style="{color: color.neonLavender}">•</span> Frontend Intern
                      @ Intelliseven Technology Solutions Inc.
                      | Jun 2024 - Jul 2024
                    </p>
                  </div>
                </div>

                <div class="relative flex flex-col gap-2 p-4">
                  <div class="absolute top-0 left-0 w-full h-full border"
                    :style="{border: `solid 1px ${color.neonLavender}`, backgroundColor: color.darkIndigo, opacity: 0.2}"
                  >
                  </div>

                  <div class="flex">
                    <div class="relative h-full aspect-square">
                      <img src="/panels/bullet-square.svg" alt="" class="absolute top-0 left-0 h-full py-1">
                    </div>

                    <p class="text-sm font-medium tracking-wider">
                      ACHIEVEMENTS
                    </p>

                    <div class="relative w-full">
                      <div class="absolute w-fit h-full">
                        <img src="/panels/section-marker.svg" alt="" class="w-auto h-full block px-4 py-1 opacity-30">
                      </div>
                    </div>
                  </div>

                  <div>
                    <p class="text-xs font-light tracking-[15%]">
                      <span :style="{color: color.neonLavender}">></span> Outstanding Intern
                    </p>
                    <p class="text-xs font-light tracking-[15%]">
                      <span :style="{color: color.neonLavender}">></span> Departmental Award
                    </p>
                  </div>
                </div>
              </div>

              <div class="grid grid-rows-[repeat(2,min-content)] gap-2 p-4">
                <div class="flex">
                  <div class="relative h-full aspect-square">
                    <img src="/panels/bullet-square.svg" alt="" class="absolute top-0 left-0 h-full py-1">
                  </div>

                  <p class="text-sm font-medium tracking-wider whitespace-nowrap">
                    TECH STACK
                  </p>

                  <div class="relative w-full">
                    <div class="absolute w-fit h-full">
                      <img src="/panels/section-marker.svg" alt="" class="w-auto h-full block px-4 py-1 opacity-30">
                    </div>
                  </div>
                </div>

                <div class="flex flex-wrap gap-1">
                  <div class="w-fit h-fit border rounded-md p-1"
                    :style="{borderColor: 'transparent', backgroundColor: color.neonLavender + 40}"
                  >
                    <p class="text-xs font-light tracking-[15%] p-0.5">
                      FRONTEND
                    </p>
                  </div>

                  <div class="w-fit h-fit grid grid-cols-[repeat(2,min-content)] gap-1 p-1 border rounded-md"
                    :style="{borderColor: color.neonLavender}"
                  >
                    <div class="relative h-full aspect-square">
                      <img src="/logos/react.svg" alt="" class="absolute top-0 left-0 h-full">
                    </div>
                    <p class="text-xs font-light tracking-[15%] p-0.5">
                      REACT
                    </p>
                  </div>
                  <div class="w-fit h-fit grid grid-cols-[repeat(2,min-content)] gap-1 p-1 border rounded-md"
                    :style="{borderColor: color.neonLavender}"
                  >
                    <div class="relative h-full aspect-square">
                      <img src="/logos/nextjs.svg" alt="" class="absolute top-0 left-0 h-full">
                    </div>
                    <p class="text-xs font-light tracking-[15%] p-0.5">
                      NEXT.JS
                    </p>
                  </div>
                  <div class="w-fit h-fit grid grid-cols-[repeat(2,min-content)] gap-1 p-1 border rounded-md"
                    :style="{borderColor: color.neonLavender}"
                  >
                    <div class="relative h-full aspect-square">
                      <img src="/logos/tailwind-css.svg" alt="" class="absolute top-0 left-0 h-full">
                    </div>
                    <p class="text-xs font-light tracking-[15%] whitespace-nowrap p-0.5">
                      TAILWIND CSS
                    </p>
                  </div>
                  <div class="w-fit h-fit grid grid-cols-[repeat(2,min-content)] gap-1 p-1 border rounded-md"
                    :style="{borderColor: color.neonLavender}"
                  >
                    <div class="relative h-full aspect-square">
                      <img src="/logos/javascript.svg" alt="" class="absolute top-0 left-0 h-full">
                    </div>
                    <p class="text-xs font-light tracking-[15%] p-0.5">
                      JAVASCRIPT
                    </p>
                  </div>
                  <div class="w-fit h-fit grid grid-cols-[repeat(2,min-content)] gap-1 p-1 border rounded-md"
                    :style="{borderColor: color.neonLavender}"
                  >
                    <div class="relative h-full aspect-square">
                      <img src="/logos/typescript.svg" alt="" class="absolute top-0 left-0 h-full">
                    </div>
                    <p class="text-xs font-light tracking-[15%] p-0.5">
                      TYPESCRIPT
                    </p>
                  </div>

                  <div class="w-fit h-fit border rounded-md p-1"
                    :style="{borderColor: 'transparent', backgroundColor: color.neonLavender + 40}"
                  >
                    <p class="text-xs font-light tracking-[15%] p-0.5">
                      BACKEND
                    </p>
                  </div>
                  <div class="w-fit h-fit grid grid-cols-[repeat(2,min-content)] gap-1 p-1 border rounded-md"
                    :style="{borderColor: color.neonLavender}"
                  >
                    <div class="relative h-full aspect-square">
                      <img src="/logos/nodejs.svg" alt="" class="absolute top-0 left-0 h-full">
                    </div>
                    <p class="text-xs font-light tracking-[15%] p-0.5">
                      NODEJS
                    </p>
                  </div>
                  <div class="w-fit h-fit grid grid-cols-[repeat(2,min-content)] gap-1 p-1 border rounded-md"
                    :style="{borderColor: color.neonLavender}"
                  >
                    <div class="relative h-full aspect-square">
                      <img src="/logos/expressjs.svg" alt="" class="absolute top-0 left-0 h-full">
                    </div>
                    <p class="text-xs font-light tracking-[15%] p-0.5">
                      EXPRESSJS
                    </p>
                  </div>
                  <div class="w-fit h-fit grid grid-cols-[repeat(2,min-content)] gap-1 p-1 border rounded-md"
                    :style="{borderColor: color.neonLavender}"
                  >
                    <div class="relative h-full aspect-square">
                      <img src="/logos/php.svg" alt="" class="absolute top-0 left-0 h-full">
                    </div>
                    <p class="text-xs font-light tracking-[15%] p-0.5">
                      PHP
                    </p>
                  </div>
                  <div class="w-fit h-fit grid grid-cols-[repeat(2,min-content)] gap-1 p-1 border rounded-md"
                    :style="{borderColor: color.neonLavender}"
                  >
                    <div class="relative h-full aspect-square">
                      <img src="/logos/mysql.svg" alt="" class="absolute top-0 left-0 h-full">
                    </div>
                    <p class="text-xs font-light tracking-[15%] p-0.5">
                      MYSQL
                    </p>
                  </div>
                  <div class="w-fit h-fit grid grid-cols-[repeat(2,min-content)] gap-1 p-1 border rounded-md"
                    :style="{borderColor: color.neonLavender}"
                  >
                    <div class="relative h-full aspect-square">
                      <img src="/logos/rest-api.svg" alt="" class="absolute top-0 left-0 h-full">
                    </div>
                    <p class="text-xs font-light tracking-[15%] whitespace-nowrap p-0.5">
                      REST API
                    </p>
                  </div>

                  <div class="w-fit h-fit border rounded-md p-1"
                    :style="{borderColor: 'transparent', backgroundColor: color.neonLavender + 40}"
                  >
                    <p class="text-xs font-light tracking-[15%] p-0.5">
                      TOOLS
                    </p>
                  </div>
                  <div class="w-fit h-fit grid grid-cols-[repeat(2,min-content)] gap-1 p-1 border rounded-md"
                    :style="{borderColor: color.neonLavender}"
                  >
                    <div class="relative h-full aspect-square">
                      <img src="/logos/git.svg" alt="" class="absolute top-0 left-0 h-full">
                    </div>
                    <p class="text-xs font-light tracking-[15%] p-0.5">
                      GIT
                    </p>
                  </div>
                  <div class="w-fit h-fit grid grid-cols-[repeat(2,min-content)] gap-1 p-1 border rounded-md"
                    :style="{borderColor: color.neonLavender}"
                  >
                    <div class="relative h-full aspect-square">
                      <img src="/logos/docker.svg" alt="" class="absolute top-0 left-0 h-full">
                    </div>
                    <p class="text-xs font-light tracking-[15%] p-0.5">
                      DOCKER
                    </p>
                  </div>
                  <div class="w-fit h-fit grid grid-cols-[repeat(2,min-content)] gap-1 p-1 border rounded-md"
                    :style="{borderColor: color.neonLavender}"
                  >
                    <div class="relative h-full aspect-square">
                      <img src="/logos/python.svg" alt="" class="absolute top-0 left-0 h-full">
                    </div>
                    <p class="text-xs font-light tracking-[15%] p-0.5">
                      PYTHON
                    </p>
                  </div>
                  <div class="w-fit h-fit grid grid-cols-[repeat(2,min-content)] gap-1 p-1 border rounded-md"
                    :style="{borderColor: color.neonLavender}"
                  >
                    <div class="relative h-full aspect-square">
                      <img src="/logos/c-sharp.svg" alt="" class="absolute top-0 left-0 h-full">
                    </div>
                    <p class="text-xs font-light tracking-[15%] p-0.5">
                      C#
                    </p>
                  </div>
                  <div class="w-fit h-fit grid grid-cols-[repeat(2,min-content)] gap-1 p-1 border rounded-md"
                    :style="{borderColor: color.neonLavender}"
                  >
                    <div class="relative h-full aspect-square">
                      <img src="/logos/unity.svg" alt="" class="absolute top-0 left-0 h-full">
                    </div>
                    <p class="text-xs font-light tracking-[15%] p-0.5">
                      UNITY
                    </p>
                  </div>
                  <div class="w-fit h-fit grid grid-cols-[repeat(2,min-content)] gap-1 p-1 border rounded-md"
                    :style="{borderColor: color.neonLavender}"
                  >
                    <div class="relative h-full aspect-square">
                      <img src="/logos/axios.svg" alt="" class="absolute top-0 left-0 h-full">
                    </div>
                    <p class="text-xs font-light tracking-[15%] p-0.5">
                      AXIOS
                    </p>
                  </div>

                </div>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>

  <section id="PROJECTS" :style="{color: color.offWhite,}" class="bg-black pt-17.5">
    <div class="flex flex-col gap-4 pb-4">
      <!-- Project 1 -->
      <div class="px-4">
        <p class="text-sm font-medium tracking-wider whitespace-nowrap pb-2">
          TinyThinker
        </p>
        <div class="container">
          <div class="carousel">
              <div class="slider">
                <div class="screenshot">
                  <img src="/screenshots/tinythinker/tinythinker1.png" alt="" class="h-full block">
                </div>
                <div class="screenshot">
                  <img src="/screenshots/tinythinker/tinythinker2.png" alt="" class="h-full block">
                </div>
                <div class="screenshot">
                  <img src="/screenshots/tinythinker/tinythinker3.png" alt="" class="h-full block">
                </div>
                <div class="screenshot">
                  <img src="/screenshots/tinythinker/tinythinker4.png" alt="" class="h-full block">
                </div>
                <div class="screenshot">
                  <img src="/screenshots/tinythinker/tinythinker5.png" alt="" class="h-full block">
                </div>
                <div class="screenshot">
                  <img src="/screenshots/tinythinker/tinythinker6.png" alt="" class="h-full block">
                </div>
                <div class="screenshot">
                  <img src="/screenshots/tinythinker/tinythinker7.png" alt="" class="h-full block">
                </div>
                <div class="screenshot">
                  <img src="/screenshots/tinythinker/tinythinker8.png" alt="" class="h-full block">
                </div>
                <div class="screenshot">
                  <img src="/screenshots/tinythinker/tinythinker9.png" alt="" class="h-full block">
                </div>
                <div class="screenshot">
                  <img src="/screenshots/tinythinker/tinythinker10.png" alt="" class="h-full block">
                </div>
                <div class="screenshot">
                  <img src="/screenshots/tinythinker/tinythinker11.png" alt="" class="h-full block">
                </div>
                <div class="screenshot">
                  <img src="/screenshots/tinythinker/tinythinker12.png" alt="" class="h-full block">
                </div>

                <div class="screenshot">
                  <img src="/screenshots/tinythinker/tinythinker1.png" alt="" class="h-full block">
                </div>
                <div class="screenshot">
                  <img src="/screenshots/tinythinker/tinythinker2.png" alt="" class="h-full block">
                </div>
                <div class="screenshot">
                  <img src="/screenshots/tinythinker/tinythinker3.png" alt="" class="h-full block">
                </div>
                <div class="screenshot">
                  <img src="/screenshots/tinythinker/tinythinker4.png" alt="" class="h-full block">
                </div>
                <div class="screenshot">
                  <img src="/screenshots/tinythinker/tinythinker5.png" alt="" class="h-full block">
                </div>
                <div class="screenshot">
                  <img src="/screenshots/tinythinker/tinythinker6.png" alt="" class="h-full block">
                </div>
                <div class="screenshot">
                  <img src="/screenshots/tinythinker/tinythinker7.png" alt="" class="h-full block">
                </div>
                <div class="screenshot">
                  <img src="/screenshots/tinythinker/tinythinker8.png" alt="" class="h-full block">
                </div>
                <div class="screenshot">
                  <img src="/screenshots/tinythinker/tinythinker9.png" alt="" class="h-full block">
                </div>
                <div class="screenshot">
                  <img src="/screenshots/tinythinker/tinythinker10.png" alt="" class="h-full block">
                </div>
                <div class="screenshot">
                  <img src="/screenshots/tinythinker/tinythinker11.png" alt="" class="h-full block">
                </div>
                <div class="screenshot">
                  <img src="/screenshots/tinythinker/tinythinker12.png" alt="" class="h-full block">
                </div>
              </div>
          </div>
        </div>
      </div>

      <!-- Project 2 -->
      <div class="px-4">
        <p class="text-sm font-medium tracking-wider whitespace-nowrap pb-2">
          lacee
        </p>
        <div class="container">
          <div class="carousel">
              <div class="slider">
                <div class="screenshot">
                  <img src="/screenshots/lacee/lacee1.png" alt="" class="h-full block">
                </div>
                <div class="screenshot">
                  <img src="/screenshots/lacee/lacee2.png" alt="" class="h-full block">
                </div>
                <div class="screenshot">
                  <img src="/screenshots/lacee/lacee3.png" alt="" class="h-full block">
                </div>
                <div class="screenshot">
                  <img src="/screenshots/lacee/lacee4.png" alt="" class="h-full block">
                </div>
                <div class="screenshot">
                  <img src="/screenshots/lacee/lacee5.png" alt="" class="h-full block">
                </div>
                <div class="screenshot">
                  <img src="/screenshots/lacee/lacee6.png" alt="" class="h-full block">
                </div>
                <div class="screenshot">
                  <img src="/screenshots/lacee/lacee7.png" alt="" class="h-full block">
                </div>
                <div class="screenshot">
                  <img src="/screenshots/lacee/lacee8.png" alt="" class="h-full block">
                </div>

                <div class="screenshot">
                  <img src="/screenshots/lacee/lacee1.png" alt="" class="h-full block">
                </div>
                <div class="screenshot">
                  <img src="/screenshots/lacee/lacee2.png" alt="" class="h-full block">
                </div>
                <div class="screenshot">
                  <img src="/screenshots/lacee/lacee3.png" alt="" class="h-full block">
                </div>
                <div class="screenshot">
                  <img src="/screenshots/lacee/lacee4.png" alt="" class="h-full block">
                </div>
                <div class="screenshot">
                  <img src="/screenshots/lacee/lacee5.png" alt="" class="h-full block">
                </div>
                <div class="screenshot">
                  <img src="/screenshots/lacee/lacee6.png" alt="" class="h-full block">
                </div>
                <div class="screenshot">
                  <img src="/screenshots/lacee/lacee7.png" alt="" class="h-full block">
                </div>
                <div class="screenshot">
                  <img src="/screenshots/lacee/lacee8.png" alt="" class="h-full block">
                </div>
              </div>
          </div>
        </div>
      </div>

      <!-- Project 3 -->
      <div class="px-4">
        <p class="text-sm font-medium tracking-wider whitespace-nowrap pb-2">
          ComSci RegEntry
        </p>
        <div class="container">
          <div class="carousel">
              <div class="slider">
                <div class="screenshot">
                  <img src="/screenshots/comsci-regentry/comsci-regentry1.png" alt="" class="h-full block">
                </div>
                <div class="screenshot">
                  <img src="/screenshots/comsci-regentry/comsci-regentry2.png" alt="" class="h-full block">
                </div>
                <div class="screenshot">
                  <img src="/screenshots/comsci-regentry/comsci-regentry3.png" alt="" class="h-full block">
                </div>
                <div class="screenshot">
                  <img src="/screenshots/comsci-regentry/comsci-regentry4.png" alt="" class="h-full block">
                </div>
                <div class="screenshot">
                  <img src="/screenshots/comsci-regentry/comsci-regentry5.png" alt="" class="h-full block">
                </div>
                <div class="screenshot">
                  <img src="/screenshots/comsci-regentry/comsci-regentry6.png" alt="" class="h-full block">
                </div>

                <div class="screenshot">
                  <img src="/screenshots/comsci-regentry/comsci-regentry1.png" alt="" class="h-full block">
                </div>
                <div class="screenshot">
                  <img src="/screenshots/comsci-regentry/comsci-regentry2.png" alt="" class="h-full block">
                </div>
                <div class="screenshot">
                  <img src="/screenshots/comsci-regentry/comsci-regentry3.png" alt="" class="h-full block">
                </div>
                <div class="screenshot">
                  <img src="/screenshots/comsci-regentry/comsci-regentry4.png" alt="" class="h-full block">
                </div>
                <div class="screenshot">
                  <img src="/screenshots/comsci-regentry/comsci-regentry5.png" alt="" class="h-full block">
                </div>
                <div class="screenshot">
                  <img src="/screenshots/comsci-regentry/comsci-regentry6.png" alt="" class="h-full block">
                </div>
              </div>
          </div>
        </div>
      </div>

      <!-- Project 4 -->
      <div class="px-4">
        <p class="text-sm font-medium tracking-wider whitespace-nowrap pb-2">
          Bubble Sheet AI
        </p>
        <div class="container">
          <div class="carousel">
              <div class="slider">
                <div class="screenshot">
                  <img src="/screenshots/bubble-sheet-ai/bubble-sheet-ai1.png" alt="" class="h-full block">
                </div>
                <div class="screenshot">
                  <img src="/screenshots/bubble-sheet-ai/bubble-sheet-ai2.png" alt="" class="h-full block">
                </div>
                <div class="screenshot">
                  <img src="/screenshots/bubble-sheet-ai/bubble-sheet-ai3.png" alt="" class="h-full block">
                </div>
                <div class="screenshot">
                  <img src="/screenshots/bubble-sheet-ai/bubble-sheet-ai4.png" alt="" class="h-full block">
                </div>
                <div class="screenshot">
                  <img src="/screenshots/bubble-sheet-ai/bubble-sheet-ai5.png" alt="" class="h-full block">
                </div>
                <div class="screenshot">
                  <img src="/screenshots/bubble-sheet-ai/bubble-sheet-ai6.png" alt="" class="h-full block">
                </div>
                <div class="screenshot">
                  <img src="/screenshots/bubble-sheet-ai/bubble-sheet-ai7.png" alt="" class="h-full block">
                </div>

                <div class="screenshot">
                  <img src="/screenshots/bubble-sheet-ai/bubble-sheet-ai1.png" alt="" class="h-full block">
                </div>
                <div class="screenshot">
                  <img src="/screenshots/bubble-sheet-ai/bubble-sheet-ai2.png" alt="" class="h-full block">
                </div>
                <div class="screenshot">
                  <img src="/screenshots/bubble-sheet-ai/bubble-sheet-ai3.png" alt="" class="h-full block">
                </div>
                <div class="screenshot">
                  <img src="/screenshots/bubble-sheet-ai/bubble-sheet-ai4.png" alt="" class="h-full block">
                </div>
                <div class="screenshot">
                  <img src="/screenshots/bubble-sheet-ai/bubble-sheet-ai5.png" alt="" class="h-full block">
                </div>
                <div class="screenshot">
                  <img src="/screenshots/bubble-sheet-ai/bubble-sheet-ai6.png" alt="" class="h-full block">
                </div>
                <div class="screenshot">
                  <img src="/screenshots/bubble-sheet-ai/bubble-sheet-ai7.png" alt="" class="h-full block">
                </div>
              </div>
          </div>
        </div>
      </div>

    </div>
  </section>
</template>

<style scoped>
  p {
    margin: 0;
  }

  .container {
    position: relative;
    max-width: 100%;
    height: 50vh;
  }

  .carousel {
    position: absolute;
    top: 0;
    left: 0;
    width: 100%;
    height: 100%;
    overflow-x: hidden;
  }

  .carousel::-webkit-scrollbar {
    display: none;
  }

  .slider {
    height: 100%;
    width: fit-content;
    display: flex;
    align-items: center;
    justify-content: center;
    gap: 16px;
    animation: reel 60s infinite linear;
  }

  .screenshot {
    flex: 0 0 auto;
    height: 100%;
    width: max-content;
  }

  @keyframes reel {
    from {
      translate: 0;
    }
    to {
      translate: -50%;
    }
  }
</style>

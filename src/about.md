---
layout: page
hasHero: true
friends:
  - name: Minecraft 高校联盟
    url: https://mualliance.cn/
    logo: /avatar/links/mua.png
    description: 联络，联合，联盟。
  - name: 南京大学 Minecraft 协会
    url: https://nmo.net.cn:25569
    logo: https://www.mualliance.cn/wp-content/uploads/2023/01/b6b9c5d1b3f4e39978dd0d5e2949bb7953611c1b.jpg
    description: 了解协会与校园服务器。
  - name: 金蛋互动
    url: https://eg.gs.cn
    logo: https://www.eggs.gold/icon.svg
    description: 独立游戏团队。
---


<HomeHero
  title="关于我们"
  subtitle="中国科学技术大学集成电路学院学生像素艺术研究小组"
  description="由中国科大爱好数字艺术作品 Minecraft 的同学们建成的兴趣小组（院级社团），致力于探索 Minecraft 及其像素艺术风格与各类学科交叉的各种可能，推广相关 IP 所代表的无限创意，打造属于科大人在数字时代的虚拟现实交流空间。"
  background="/background/general/2.jpg"
/>

<div v-reveal style="display: flex; flex-wrap: wrap; justify-content: center; gap: 1rem; padding: 3rem 0;">

<LinkCard :link="{ name: 'USTCraft 用户中心', url: 'https://auth.lylighte.cc', image: '/avatar/st.png', description: '由此畅玩我们的服务器' }" />

<LinkCard :link="{ name: '社团在 BiliBili', url: 'https://space.bilibili.com/3546788017474530', image: '/logo.png', description: '哔哩哔哩 (゜-゜)つロ 干杯~' }" />

<LinkCard :link="{ name: '社团在 GitHub', url: 'https://github.com/USTCraft', image: '/avatar/github.png', description: '浏览我们的开源项目' }" />

</div>

## 品牌项目

USTCraft 开设了一系列第二课堂品牌活动，旨在借助 Minecraft 创新活动形式，培养科大同学们的创意设计和技术实践能力。

<HomeIntro
  title="方寸天地"
  description="Minecraft 系列建筑活动，致力于在 Minecraft 的像素宇宙中，引导同学们以数字建造的方式表达真实世界或虚拟世界的空间设计美学。"
  image="/background/news/inchworld.jpg"
/>

<HomeIntro
  title="嘉年华"
  description="线下 Minecraft 创意体验活动，为校园年度盛事带来全新的风景。2026 嘉年华像素艺术小组摊位吸引了众多同学参与其中，体验 Minecraft 的创意魅力。"
  image="/background/news/postcard-0.jpg"
  :right="true"
/>

<HomeIntro
  title="特色讲座"
  description="USTCraft 与高校 Minecraft 社区的资深玩家和开发者合作，定期举办特色讲座，分享 Minecraft 的创意玩法、技术实现和社区建设经验，帮助同学们拓展视野，提升技能。"
  image="/background/general/1.jpg"
/>

## 社区进展

截至 2026 年底，服务器推进了 28 个主周目，以及不计其数的支线周目……

<HomeIntro
  title="28th"
  description="在 FreeTerraForged 的世界里，探索群山间低洼的河谷，更加开阔平坦的平原，以及数百米高的恶地峡谷崖壁。"
  image="/background/general/28th-freeterraforged.jpg"
  :right="true"
/>

<HomeIntro
  title="27th"
  description="在 2025 年末社区转型、社团成立后，社区对服务器运行模式进行的新探索。"
  image="/background/general/27th-wheat.jpg"
/>

<HomeIntro
  title="神秘服务器"
  description="有趣的支线周目，探索各类奇妙的玩法，带来意想不到的惊喜和乐趣。"
  image="/background/mysterious/1.jpg"
  :right="true"
/>

## 友情链接

<FriendLinks :links="$frontmatter.friends" />

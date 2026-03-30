---
layout: ../layouts/PageLayout.astro
title: "歌单"
description: "我喜欢的音乐"
---

这里可以放你喜欢的音乐歌单。

使用 `{% media audio %}` 标签嵌入网易云音乐或 QQ 音乐歌单：

```markdown
{% media audio %}
- title: 我的歌单
  list:
    - https://music.163.com/#/playlist?id=你的歌单ID
{% endmedia %}
```

{% media audio %}
- title: 网易云
  list:
    - https://music.163.com/#/my/m/music/playlist?id=4976063491
- title: QQ 音乐
  list:
    - https://y.qq.com/n/ryqq_v2/playlist/3224451923
{% endmedia %}

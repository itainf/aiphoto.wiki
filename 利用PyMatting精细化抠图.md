### 通过 pymatting 抠图,替换成证件照背景

**前言**

> pymatting 抠图效果图

![image-20200708192051655](https://raw.githubusercontent.com/wiki/itainf/aiphoto/%E5%88%A9%E7%94%A8PyMatting%E7%B2%BE%E7%BB%86%E5%8C%96%E6%8A%A0%E5%9B%BE.assets/image-20200708192051655.png)



pymatting 安装

```
git clone https://github.com/pymatting/pymatting
cd pymatting
pip3 install .
```

 **一. 通过alpha 得到  trimap**

新建文件 to_standard_trimap.py ,提供 to_standard_trimap, 接收 alpha 转换成 trimap



**二.通过trimap 得到,获取一个(红 黄 蓝)底得背景图片**

新建文件 to_background.py ,提供 to_background 方法

```python
colour_dict = {
    "white": (255, 255, 255),
    "red": (255, 0, 0),
    "blue": (67, 142, 219)
}


def to_background(org, resize_trimap, id_image, colour):
    """
        org：原始图片
        resize_trimap：trimap
        id_image：新图片
        colour: 背景颜色
    """
```



**三.测试**

新建 main.py 

```python
    org_img = "..\\aiphoto\\img\\meinv.jpg"
    alpha_img = "..\\aiphoto\\img\\meinv_alpha.png"
    alpha_resize_img = "..\\aiphoto\\img\\meinv_alpha_resize.png"
 
    # 通过u_2_net 获取 alpha
    my_u2net_test.test_seg_trimap(org_img, alpha_img, alpha_resize_img)
    
    # 通过alpha 获取 trimap
    trimap = "..\\aiphoto\\img\\meinv_trimap_resize.png"
    to_standard_trimap.to_standard_trimap(alpha_resize_img, trimap)

    # 证件照添加纯色背景
    id_image = "..\\aiphoto\\img\\meinv_id_grid.png"
    to_background.to_background_grid(org_img, trimap, id_image)
```

![image-20200708192051655](https://raw.githubusercontent.com/wiki/itainf/aiphoto/%E5%88%A9%E7%94%A8PyMatting%E7%B2%BE%E7%BB%86%E5%8C%96%E6%8A%A0%E5%9B%BE.assets/image-20200708192051655.png)
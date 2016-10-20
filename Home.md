Welcome to the nychifan wiki!

##
一个网站

##User
商家
用户

##功能划分
- 注册/登陆
    - EMAIl
    - wechat
- 主页
    - 商家主页
        - 订单
             - 未来订单
             - 历史订单
        - 我的菜
             - 发布新菜
             - 更改我的菜
        - 我的状态
             - 更新状态（位置...)
             - 提醒客人
        - 我的行程（给用户看的）
             - 发布我的行程
    - 用户主页
        - 我的取餐位置（圈子）
        - 明天的菜单（菜列出商家信息）
              - 点菜
        - 如果有将来订单则默认显示将来订单：查看我的订单
              - 将来订单
                  - 菜
                  - 商家提醒信息
                  - 评价
              - 历史订单

##UI Design


##DB

##URL
```
/homepage: sign up/sign in
Vendor: /vendor/00001 User and Vendor see different page
Dish: /vendor/00001/dish/00001 用户查 商家Del/Modify/Add/View
Order: /order/00001
User: /user/00001 user's homepage
Profile: /user/00001/profile
         /vendor/00001/profile
Delivery /delivery/00002
```

> :id number
> :name string

| Resource  | RESTful URL |
| --- | --- |
| Vendor | /vendors/:id  |
| Dish   | /dishes/:id  |



? 批量删除订单: delete delivery
? delivery belongs to vendor?


##TODO
RESTful
Mobile
推荐菜
商家促销

##架构

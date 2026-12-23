---
title: debian13在连接手机移动热点时,只有ipv6地址没有ipv4地址
date: 2026-12-23 23:11:00
tags:
    - ipv4
    - dhcp
categories: Linux
---

dhcp 获取ipv4地址失败,手机热点已经分配了ipv4地址,但是state changed no lease

一次执行以下命令:

```bash

nmcli connection show --active

# 让Debian连接手机热点时,使用无线网卡原本的硬件mac地址,而不是随机生成或克隆的地址
# dhcp 根据客户端MAC地址记录ipv4租约
sudo nmcli connection modify "热点名称" 802-11-wireless.cloned-mac-address \
    permanent

```
然后关闭手机热点,再重新打开,继续执行以下命令

```bash
sudo nmcli connection down "2002"
sudo nmcli connection up "2002"
```
最后查看是否获得ipv4

```bash
ip -4 addr
```

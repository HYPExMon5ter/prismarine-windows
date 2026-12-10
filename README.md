# prismarine-windows

[![Build Status](https://github.com/PrismarineJS/prismarine-windows/workflows/CI/badge.svg)](https://github.com/PrismarineJS/prismarine-windows/actions?query=workflow%3A%22CI%22)

Represent minecraft windows. Check [mineflayer-web-inventory](https://github.com/ImHarvol/mineflayer-web-inventory) to display windows.

Read the [API](API.md).

## About this fork

A fork of [PrismarineJS/prismarine-windows](https://github.com/PrismarineJS/prismarine-windows) 2.10.0, made for [this Mineflayer fork](https://github.com/HYPExMon5ter/mineflayer). It adds the windows of Java 26.4: the new 63-slot `minecraft:jukebox` takes menu ID 8, which moves the menus from `anvil` to `stonecutter` up by one. Other versions are unchanged.

## Usage

```js
const windows = require('prismarine-windows')('1.8')
const Item = require('prismarine-item')('1.8')

const inv = windows.createWindow(1, 'minecraft:inventory', 'inv', 36)

inv.updateSlot(10, new Item(256, 1))

console.log(inv.items())

```

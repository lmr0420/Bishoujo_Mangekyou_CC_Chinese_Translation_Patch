# 《Bishoujo Mangekyou CC》Chinese Translation Patch

十五周年纪念版汉化补丁制作中，使用方法请看最下面的流程
Simplified Chinese translation patch project for *Bishoujo Mangekyou CC* .

目前的文本都在各个Part文件夹里的.s里面，游玩或者阅读的时候觉得有问题可以修改一下。第一部的汉化美少女万华镜2吧有。

目前的进度是二代的所有非H部分和H部分的前7个memory，另外第六个即浴室的memory的.s文件有问题，H部分结束后会直接继续游玩而不是跳转回memory选择菜单。H部分的.s文件开头都是w@，可以去看看，目前很多地方还没润色。

需要联系我可以去贴吧，那边看消息比较频繁一点，不过这里也会看的，不会安装的话可以问我
贴吧汉化原贴：https://tieba.baidu.com/p/11225202320

## Tools
## Acknowledgments & Third-Party Tools

- **[GARbro](https://github.com/morkt/GARbro)**: Unpacks game archive files (such as `.pack`) to extract script files for local patching.
- **[VNTextPatch-net8](https://github.com/rafael-vasconcellos/VNTextPatch-net8)**: Extracts script text to `.jsonl` and injects translated lines back into `.s` files via `insertlocal`.
- **[qliepack](https://github.com/Ginsakura/qliepack)** (`qliepackV1`): Repacks modified script directories into `data*.pack` archives.
- **[MinHook](https://github.com/TsudaKageyu/minhook)**: Windows API hooking library used for file redirection (`CreateFileA`/`CreateFileW`) to load patched `data*.pack` archives.

## Workflow

补丁流程：先把2个.dll文件放入游戏根目录，再用[GARbro](https://github.com/morkt/GARbro) 解包游戏文件夹GameData中的含文本的.pack文件，之后用对应Part里的汉化过的.s文件替换，最后用 **[qliepack](https://github.com/Ginsakura/qliepack)** 重新封包后在游戏根目录新建patch文件夹放入即可游玩。
1. Inject `.jsonl` translations into clean `.s` scripts using `VNTextPatch insertlocal`.
2. Repack the script folder into `data8.pack` using `qliepackV1`.
3. Place or redirect `data8.pack` to the patch target path and test in-game.

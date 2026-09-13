ESLyric导出了COM接口用于WSH等JS面板控制相关设置。

### 脚本接口
```
interface IESLyricWindowControl
{
Methods:
    void SetTextRenderer(int p); // 已废弃，渲染引擎固定为Direct2D/DWrite，调用不再生效
    void SetTextColor(int color); // 设置普通文本颜色，可使用WSH面板示例中的RGB辅助函数，颜色下同。设置后自动启用使用自定义颜色选项
    void SetTextHighlightColor(int color); // 设置高亮颜色，设置后自动启用使用自定义颜色选项
    void SetTextFont(string name, float pxSize, int style); // 设置文本字体，参数同WSH面板中gdi.Font。设置后自动启用使用自定义字体选项
    void SetTextAlign(int p); // 设置歌词对齐方式，索引从0开始，对应面板右键菜单对齐方式顺序
    void SetBackgroundType(int p); // 设置背景类型，索引从0开始，对应界面上下拉列表配置顺序
    void SetBackgroundColor(int color); // 设置背景颜色，设置后自动启用使用自定义背景色选项。
    void SetBackgroundImageSource(int p); // 已废弃，背景图源改由界面上的图片来源列表配置，调用不再生效
    void SetBackgroundAlbumArtType(int p); // 已废弃，同上
    void SetBackgroundImagePath(string p); // 设置自定义背景路径，传空字符串表示清除该路径
    void SetBackgroundShuttleInterval(int p); // 设置背景切换间隔，小于等于0时禁用切换，否则启用且设置对应间隔
    void SetBackgroundImageFit(int p); // 设置图片契合方式, 索引从0开始，对应界面上下拉列表配置顺序
    void SetBackgroundImageBlendAlpha(int p); // 设置背景混合程度，小于0时禁用，否则启用并设置为对应值，取值范围[0, 100]
    void SetBackgroundImageBlurRadius(int p); // 设置背景模糊程度，小于0时禁用，否则启用并设置为对应值，取值范围[0, 255]
    void SetVertMargin(int top, int bottom); // 设置垂直间距，bottom省略时仅设置上间距；取值范围[0, 面板高度的一半]
    void SetHorizMargin(int left, int right); // 设置水平间距，right省略时仅设置左间距；取值范围[0, 面板宽度的一半]
    void SetLineSpace(int p); // 设置行间距，取值范围[0, 32767]
    void SetSentenceSpace(int p); // 设置句间距，取值范围[0, 32767]
    void SetTitleFormatText(string p); // 设置格式标题文本
    void SetLayoutName(string p); // 根据布局名称设置布局，同时启用自定义布局；传空字符串表示恢复内置默认布局
    void SetVariesFontDeltaHeight(int p); // 设置高亮行放大歌词(高亮行歌词渐大)，小于等于0时禁用，否则启用并设置为对应值
    void RunContextMenu(string cmd); // 执行面板菜单命令，如 x.RunContextMenu("对齐方式/居中对齐");

    // 文本样式
    void SetTextPlayedColor(int color); // 设置已播放文本颜色，设置后自动启用使用自定义颜色选项
    void SetTextShadowOffset(int p); // 设置阴影偏移，小于0时禁用，否则启用并把横纵偏移都设为对应值，取值范围[0, 128]
    void SetTextShadowColor(int color); // 设置阴影颜色
    void SetTextOutlineWidth(float width); // 设置轮廓宽度，小于0时禁用，否则启用并设置为对应值，取值范围[0, 100]
    void SetTextOutlineColor(int color); // 设置轮廓颜色
    void SetTextFadeHeight(int p); // 设置渐隐高度(歌词渐隐)，小于0时禁用，否则启用并设置为对应值，0表示自动
    void SetHighlightBoldFont(int enabled); // 高亮行歌词是否变粗
    void SetHighlightLineOffset(int p); // 设置高亮行歌词偏移，小于0时禁用，否则启用并设置为对应值
    void SetHighlightNoTimestampsLyric(int enabled); // 无时间戳歌词行是否也高亮
    void SetShowAlterLyric(int enabled); // 是否显示参照行歌词
    void SetTextAutoScroll(int enabled); // 无时间戳歌词是否自动滚动
    void SetUnwarpLyricLine(int enabled); // 歌词是否不折行(对应界面"歌词换行"复选框，语义相反)
    void SetRenderHorizontalLyric(int enabled); // 是否水平滚动显示歌词
    void SetScrollStyle(int style); // 设置滚动样式，0: 缓动, 1: 水平缓动, 2: 弹性滚动；设置后同步水平滚动开关
    void SetKaraokeMode(int mode); // 设置卡拉OK模式，0: 关, 1: 总是开启, 2: 当显示增强型歌词时开启

    // 自定义选项开关，关闭后回到foobar2000主题的字体/颜色，重新开启则恢复之前设置的自定义值
    void SetUseCustomFont(int enabled); // 是否使用自定义字体
    void SetUseCustomTextColor(int enabled); // 是否使用自定义普通文本颜色
    void SetUseCustomHighlightColor(int enabled); // 是否使用自定义高亮颜色
    void SetUseCustomBackgroundColor(int enabled); // 是否使用自定义背景颜色
    void SetUseCustomTextPlayedColor(int enabled); // 是否使用自定义已播放文本颜色
};

interface IESLyricControl
{
Properties:
    [r]    string Version; // ESLyric版本号
    [r,w]  string BannerText; // 标识文本
Methods:
    void SetPlayingLyricChangedCallback(callback); // 设置当前播放歌词更改回调
    void RequestLyric(string title, string artist); // 请求歌词
    IESLyricWindowControl GetByGuid(string guid); // 根据面板GUID获取对应的ESLyric控制接口
    IESLyricWindowControl GetAll(); // 根据全部ESLyric面板的控制接口
};

```

### 参数约定

- 颜色参数为ARGB整数(0xAARRGGBB)，可用示例中的`RGB`辅助函数。颜色类接口会自动打开对应的"使用自定义颜色"选项，可用`SetUseCustom*`系列接口关闭。
- 布尔型开关参数：非0为开启，0为关闭。
- 形如"小于0时禁用"的参数：负值表示关闭该特性，其余取值表示启用并设置对应数值。
- 空字符串：`SetLayoutName("")`表示恢复内置默认布局；`SetBackgroundImagePath("")`表示清除自定义背景路径。
- 关闭自定义字体/颜色选项后，面板回到foobar2000主题的字体与颜色，之前设置的自定义值会保留，重新开启即可恢复。

### 使用示例

使用脚本接口前需开启开关<br/><br/>
方式1：<br/>
工具->ESLyric->高级选项: `pref.script.expose` 设置为 1<br/>
<br/>
方式2: <br/>
插件同目录创建`enable_script_control`空文件
或`initial_enable_script_control`，后者在启动一次播放器后删除。
<br/>


设置后重启`foobar2000`生效

```
function RGB(r, g, b) {
	return (0xff000000 | (r << 16) | (g << 8) | (b));
}

// 创建控制接口IESLyricControl对象
var eslCtrl = new ActiveXObject("ESLyric");
// 获取全部ESLyric面板控制对象，整体修改
var eslPanels = eslCtrl.GetAll();
// 设置普通文本颜色
eslPanels.SetTextColor(RGB(255,0,0));
// 关闭自定义普通文本颜色，回到foobar2000主题色
eslPanels.SetUseCustomTextColor(0);
// ... 
```

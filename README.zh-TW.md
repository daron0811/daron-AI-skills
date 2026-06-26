# daron-AI-skills

[English](README.md) | **繁體中文**

個人 AI 技能庫：適用於多模型的提示詞模板收錄。

## 技能 (Skills)

### [amplify-shader-edit](skills/amplify-shader-edit/SKILL.md)

逐行手改 **Amplify Shader Editor (ASE)** 的 `.shader` 檔，讓 shader 在 Unity 能正常編譯，同時保留在 ASE 節點圖中可被編輯的能力——適用於你無法自己開啟 ASE GUI 的情況。

一個 ASE shader 由三個互相耦合、必須保持同步的部分組成：

1. **產生的 CG/HLSL**——Unity 實際編譯與算繪的內容。
2. **`/*ASEBEGIN ... ASEEND*/`**——ASE 視窗讀取的序列化節點圖。
3. **`//CHKSM=...`**——ASE 用來偵測外部修改的校驗碼。

關鍵規則：**節點圖才是 ASE 的真實來源 (source of truth)**——在 ASE 中按下 *Save* 會從節點圖重新產生整段 CG 內容，因此任何修改都必須「同時」改 CG 內容與節點圖，並維持兩者語意一致。

**使用時機**：當你要在以 Amplify Shader Editor 製作的 shader 中新增或修改功能／屬性時（該檔含有 `/*ASEBEGIN ... ASEEND*/` 區塊，以及 `CustomEditor "AmplifyShaderEditor.MaterialInspector"`），無論 master node 是 Built-in 的 `StandardSurfaceOutput` 或 `TemplateMultiPassMasterNode`（UI/Unlit/URP/HDRP）。

重點：
- 編輯前先辨識兩種 ASE paradigm（surface output 與 template master）。
- 「Clone, never invent（複製，別自創）」——複製一行真實的序列化節點，只改 id／位置／名稱／預設值，確保欄位格式永遠符合 ASE 的解析器。
- 維持 `Properties` 區塊、CG `uniform`、節點圖屬性節點三者一致。
- 透過 Custom Expression 節點處理迴圈／迭代，並向使用者提示效能成本。
- 提供詳細的[節點參考文件](skills/amplify-shader-edit/reference/node-reference.md)，含各節點欄位說明與完整範例。

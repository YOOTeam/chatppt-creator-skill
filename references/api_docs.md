# ChatPPT-Creator API 文档参考

## 1. PPT 文档生成 (`/apps/ppt-create`)
**接口地址：** `https://saas.api.yoo-ai.com/apps/ppt-create`  
**请求方式：** POST  
**Body 参数 (JSON):**
| 参数名 | 类型 | 描述 |
| --- | --- | --- |
| text | string | PPT 主题或简述 |
| custom_data | object | 结构化大纲数据 |
| font_name | string | 字体名称 |
| language | string | 语言 |
| color | string | 主色调 |
| report | boolean | 是否开启在线编辑报告模式 (默认为 true) |

### `custom_data` 结构示例 (JSON Schema)
```json
{
  "title": "项目标题",
  "sub_title": "可选副标题",
  "author": "作者名",
  "catalogs": [
    {
      "catalog": "一级章节标题",
      "sub_catalog": ["页面1主题", "页面2主题"]
    }
  ],
  "contents": [
    {
      "catalog_index": 0,
      "sub_catalog_index": 0,
      "content": [
        {
          "key": "要点标题",
          "value": "详细论述内容（建议 150 字以上）"
        }
      ]
    }
  ]
}
```

## 2. PPT 任务扩展/重新生成 (`/apps/ppt-create-task`)
**接口地址：** `https://saas.api.yoo-ai.com/apps/ppt-create-task`  
**请求方式：** POST  
**用途：** 重新生成、更换风格、生成演讲稿。  
**参数:**
| 参数名 | 类型 | 必填 | 描述 | 默认值 |
| --- | --- | --- | --- | --- |
| id | string | Y | 任务 ID | |
| report | boolean | N | 是否开启在线编辑报告模式 | true |
| cover_id | string | N | 模板 ID | |
| transition | string | N | 动画 [1-使用, 2-不使用] | 2 |
| note | string | N | 演讲稿备注 [0-不生成, 1-生成] | |
| font_name | string | N | 字体 [黑体、宋体、仿宋、幼圆、楷体、隶书] | |
| color | string | N | 模版颜色 ["紫色"..."蓝色"..."粉色"] | |

## 3. 在线编辑器链接 (`/apps/ppt-editor`)
**接口地址：** `https://saas.api.yoo-ai.com/apps/ppt-editor`
**请求方式：** POST
| 参数名 | 类型 | 必填 | 描述 | 默认值 |
| --- | --- | --- | --- | --- |
| id | string | Y | 任务 ID | |
| report | boolean | N | 是否开启报告模式 | true |
| expire | int | N | 过期时间 (秒) | 86400 |

## 4. 模板封面预览 (`/apps/ppt-cover`)
**接口地址：** `https://saas.api.yoo-ai.com/apps/ppt-cover`  
**请求方式：** POST  
**Body 参数 (JSON):**
| 参数名 | 类型 | 必填 | 描述 | 默认值 |
| --- | --- | --- | --- | --- |
| title | string | Y | PPT 标题 | |
| count | int | N | 返回数量 (0,4] | 1 |
| user_name | string | N | 作者 | 尤小优 |
| color | string | N | 主题色 | |
| style | string | N | 风格 (科技风, 商务风, 小清新, 极简风, 中国风, 可爱卡通) | |
| size | string | N | 预览图大小 (1, 2, 3) | 3 |

## 5. 插入页面 (`/apps/ppt-page`)
**接口地址：** `https://saas.api.yoo-ai.com/apps/ppt-page`  
**请求方式：** POST  
**参数:**
| 参数名 | 类型 | 描述 |
| --- | --- | --- |
| id | string | 任务 ID |
| page_index | string | 插入位置 |
| type | string | 页面类型 |
| text | string | 页面内容 |

## 6. 获取生成 PPT 结果 (`/apps/ppt-result`)
**接口地址：** `https://saas.api.yoo-ai.com/apps/ppt-result`  
**请求方式：** GET  
**参数:** `id`

## 7. PPT 下载 (`/apps/ppt-download`)
**接口地址：** `https://saas.api.yoo-ai.com/apps/ppt-download`  
**请求方式：** GET  
**参数:** `id`

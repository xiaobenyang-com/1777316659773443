# 图表生成工具 Generate Echarts

MCP ECharts 是一个基于 Apache ECharts 的动态图表生成和数据分析工具，支持多种导出格式和 MinIO 对象存储集成。
MCP ECharts is a dynamic chart generation and data analysis tool based on Apache ECharts, supporting multiple export formats and MinIO object storage integration.## 工具列表 Tool List

本MCP服务封装下列工具，可让模型通过标准化接口调用以下功能。 本MCP服务封装下列工具，可让模型通过标准化接口调用以下功能。

| 工具 Tool   | 描述 Description         |
|-------|--------------------|
| generate_echarts | Generate visual charts using Apache ECharts with echarts option and configuration dynamically. Apache ECharts is an Open Source JavaScript Visualization Library, which is used to create interactive charts and visualizations in web applications. It supports a wide range of chart types, including line charts, bar charts, pie charts, scatter plots, and more. ECharts is highly customizable and can be integrated with various data sources to create dynamic visualizations. |
| generate_line_chart | Generate a line chart to show trends over time, such as, the ratio of Apple computer sales to Apple's profits changed from 2000 to 2016. |
| generate_bar_chart | Generate a bar chart to show data for numerical comparisons among different categories, such as, comparing categorical data and for horizontal comparisons. |
| generate_pie_chart | Generate a pie chart to show the proportion of parts, such as, market share and budget allocation. |
| generate_radar_chart | Generate a radar chart to display multidimensional data (four dimensions or more), such as, evaluate Huawei and Apple phones in terms of five dimensions: ease of use, functionality, camera, benchmark scores, and battery life. |
| generate_scatter_chart | Generate a scatter chart to show the relationship between two variables, helps discover their relationship or trends, such as, the strength of correlation, data distribution patterns. |
| generate_sankey_chart | Generate a sankey chart to visualize the flow of data between different stages or categories, such as, the user journey from landing on a page to completing a purchase. |
| generate_funnel_chart | Generate a funnel chart to visualize the progressive reduction of data as it passes through stages, such as, the conversion rates of users from visiting a website to completing a purchase. |
| generate_gauge_chart | Generate a gauge chart to display single indicator's current status, such as, CPU usage rate, completion progress, or performance scores. |
| generate_treemap_chart | Generate a treemap chart to display hierarchical data and can intuitively show comparisons between items at the same level, such as, show disk space usage with treemap. |
| generate_sunburst_chart | Generate a sunburst chart to display multi-level hierarchical data, such as, organizational structure, file system hierarchy, or category breakdown. |
| generate_heatmap_chart | Generate a heatmap chart to display data density or intensity distribution, such as, user activity patterns by time and day, or correlation matrix. |
| generate_candlestick_chart | Generate a candlestick chart for financial data visualization, such as, stock prices, cryptocurrency prices, or other OHLC (Open-High-Low-Close) data. |
| generate_boxplot_chart | Generate a boxplot chart to show data for statistical summaries among different categories, such as, comparing the distribution of data points across categories. |
| generate_graph_chart | Generate a network graph chart to show relationships (edges) between entities (nodes), such as, relationships between people in social networks. |
| generate_parallel_chart | Generate a parallel coordinates chart to display multi-dimensional data, such as, comparing different products across multiple attributes. |
| generate_tree_chart | Generate a tree chart to display hierarchical data structure, such as, organizational chart, family tree, or file directory structure. |


## 检查服务 ## Inspector

工具在线测试： [https://mcp.xiaobenyang.com/inspector/1777316659773443](https://mcp.xiaobenyang.com/inspector/1777316659773443)

Online Tool test [https://mcp.xiaobenyang.com/inspector/1777316659773443](https://mcp.xiaobenyang.com/inspector/1777316659773443)

## 服务配置 MCP Server Config


> #### 如何获取 XBY-APIKEY ？ How to get XBY-APIKEY ?
> 访问小笨羊科技网站 [https://xiaobenyang.com](https://xiaobenyang.com)，注册用户即可获得APIKEY
> Visit XiaoBenYang website [https://xiaobenyang.com](https://xiaobenyang.com), register and get the APIKEY.

### SSE
```json
{
  "mcpServers": {
    "图表生成工具": {
      "headers": {
        "XBY-APIKEY": "<YOUR_XBY_APIKEY>"
      },
      "type": "sse",
      "url": "https://mcp.xiaobenyang.com/1777316659773443/sse"
    }
  }
}
```
### STREAMABLE HTTP
```json
{
  "mcpServers": {
    "图表生成工具": {
      "headers": {
        "XBY-APIKEY": "<YOUR_XBY_APIKEY>"
      },
      "type": "streamable_http",
      "url": "https://mcp.xiaobenyang.com/1777316659773443/mcp"
    }
  }
}
```
### STDIO
```json
{
    "mcpServers": {
        "图表生成工具": {
          "command": "npx",
          "args": [
            "-y",
            "xiaobenyang-mcp"
          ],
          "env": {
            "XBY_APIKEY": "<YOUR_XBY_APIKEY>",
            "mcpId": "1777316659773443",
          },
          "transport": "stdio"
        }
      }
}

```

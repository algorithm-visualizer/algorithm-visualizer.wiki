# ChartTracer

Visualize a one-dimensional array into a bar chart. [Usage](https://github.com/search?q=ChartTracer+repo%3Aalgorithm-visualizer%2Falgorithms&type=Code)

## Methods

<table>
  <thead>
    <th>Name</th>
    <th>Description</th>
    <th></th>
  </thead>
  <tbody>
    <tr>
      <td align="right"><b>ChartTracer</b></td>
      <td>Create a ChartTracer object.</td>
      <td><a href="https://github.com/search?q=ChartTracer+ChartTracer+repo%3Aalgorithm-visualizer%2Falgorithms&type=Code">Usage</a></td>
    </tr>
    <tr>
      <td colspan="3">
        <pre lang="java">new ChartTracer(String title = "ChartTracer")</pre>
      </td>
    </tr>
    <tr>
      <td align="right"><b>set</b></td>
      <td>Set <code>array1d</code> to visualize.</td>
      <td><a href="https://github.com/search?q=ChartTracer+set+repo%3Aalgorithm-visualizer%2Falgorithms&type=Code">Usage</a></td>
    </tr>
    <tr>
      <td colspan="3">
        <pre lang="java">ChartTracer set(Object[] array1d = [])</pre>
      </td>
    </tr>
    <tr>
      <td align="right"><b>reset</b></td>
      <td>Reset data.</td>
      <td><a href="https://github.com/search?q=ChartTracer+reset+repo%3Aalgorithm-visualizer%2Falgorithms&type=Code">Usage</a></td>
    </tr>
    <tr>
      <td colspan="3">
        <pre lang="java">ChartTracer reset()</pre>
      </td>
    </tr>
    <tr>
      <td align="right"><b>delay</b></td>
      <td>Pause to show changes in all tracers.</td>
      <td><a href="https://github.com/search?q=ChartTracer+delay+repo%3Aalgorithm-visualizer%2Falgorithms&type=Code">Usage</a></td>
    </tr>
    <tr>
      <td colspan="3">
        <pre lang="java">ChartTracer delay()</pre>
      </td>
    </tr>
    <tr>
      <td align="right"><b>patch</b></td>
      <td>Notify that the value at (<code>x</code>) has been changed to <code>v</code>.</td>
      <td><a href="https://github.com/search?q=ChartTracer+patch+repo%3Aalgorithm-visualizer%2Falgorithms&type=Code">Usage</a></td>
    </tr>
    <tr>
      <td colspan="3">
        <pre lang="java">ChartTracer patch(int x, Object v)</pre>
      </td>
    </tr>
    <tr>
      <td align="right"><b>depatch</b></td>
      <td>Stop notifying that the value at (<code>x</code>) has been changed.</td>
      <td><a href="https://github.com/search?q=ChartTracer+depatch+repo%3Aalgorithm-visualizer%2Falgorithms&type=Code">Usage</a></td>
    </tr>
    <tr>
      <td colspan="3">
        <pre lang="java">ChartTracer depatch(int x)</pre>
      </td>
    </tr>
    <tr>
      <td align="right"><b>select</b></td>
      <td>Select (<code>x</code>).</td>
      <td><a href="https://github.com/search?q=ChartTracer+select+repo%3Aalgorithm-visualizer%2Falgorithms&type=Code">Usage</a></td>
    </tr>
    <tr>
      <td colspan="3">
        <pre lang="java">ChartTracer select(int x)</pre>
      </td>
    </tr>
    <tr>
      <td align="right"><b>select</b></td>
      <td>Select from (<code>sx</code>) to (<code>ex</code>).</td>
      <td><a href="https://github.com/search?q=ChartTracer+select+repo%3Aalgorithm-visualizer%2Falgorithms&type=Code">Usage</a></td>
    </tr>
    <tr>
      <td colspan="3">
        <pre lang="java">ChartTracer select(int sx, int ex)</pre>
      </td>
    </tr>
    <tr>
      <td align="right"><b>deselect</b></td>
      <td>Stop selecting (<code>x</code>).</td>
      <td><a href="https://github.com/search?q=ChartTracer+deselect+repo%3Aalgorithm-visualizer%2Falgorithms&type=Code">Usage</a></td>
    </tr>
    <tr>
      <td colspan="3">
        <pre lang="java">ChartTracer deselect(int x)</pre>
      </td>
    </tr>
    <tr>
      <td align="right"><b>deselect</b></td>
      <td>Stop selecting from (<code>sx</code>) to (<code>ex</code>).</td>
      <td><a href="https://github.com/search?q=ChartTracer+deselect+repo%3Aalgorithm-visualizer%2Falgorithms&type=Code">Usage</a></td>
    </tr>
    <tr>
      <td colspan="3">
        <pre lang="java">ChartTracer deselect(int sx, int ex)</pre>
      </td>
    </tr>
    <tr>
      <td align="right"><b>chart</b></td>
      <td>Synchronize data with <code>chartTracer</code>.</td>
      <td><a href="https://github.com/search?q=ChartTracer+chart+repo%3Aalgorithm-visualizer%2Falgorithms&type=Code">Usage</a></td>
    </tr>
    <tr>
      <td colspan="3">
        <pre lang="java">ChartTracer chart(ChartTracer chartTracer)</pre>
      </td>
    </tr>
  </tbody>
</table>
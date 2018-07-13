# Array1DTracer

Visualize a one-dimensional array into a table. [Usage](https://github.com/search?q=Array1DTracer+repo%3Aalgorithm-visualizer%2Falgorithms&type=Code)

## Methods

<table>
  <thead>
    <th>Name</th>
    <th>Description</th>
    <th></th>
  </thead>
  <tbody>
    <tr>
      <td align="right"><b>Array1DTracer</b></td>
      <td>Create an Array1DTracer object.</td>
      <td><a href="https://github.com/search?q=Array1DTracer+Array1DTracer+repo%3Aalgorithm-visualizer%2Falgorithms&type=Code">Usage</a></td>
    </tr>
    <tr>
      <td colspan="3">
        <pre lang="java">new Array1DTracer(String title = "Array1DTracer")</pre>
      </td>
    </tr>
    <tr>
      <td align="right"><b>set</b></td>
      <td>Set <code>array1d</code> to visualize.</td>
      <td><a href="https://github.com/search?q=Array1DTracer+set+repo%3Aalgorithm-visualizer%2Falgorithms&type=Code">Usage</a></td>
    </tr>
    <tr>
      <td colspan="3">
        <pre lang="java">Array1DTracer set(Object[] array1d = [])</pre>
      </td>
    </tr>
    <tr>
      <td align="right"><b>reset</b></td>
      <td>Reset data.</td>
      <td><a href="https://github.com/search?q=Array1DTracer+reset+repo%3Aalgorithm-visualizer%2Falgorithms&type=Code">Usage</a></td>
    </tr>
    <tr>
      <td colspan="3">
        <pre lang="java">Array1DTracer reset()</pre>
      </td>
    </tr>
    <tr>
      <td align="right"><b>delay</b></td>
      <td>Pause to show changes in all tracers.</td>
      <td><a href="https://github.com/search?q=Array1DTracer+delay+repo%3Aalgorithm-visualizer%2Falgorithms&type=Code">Usage</a></td>
    </tr>
    <tr>
      <td colspan="3">
        <pre lang="java">Array1DTracer delay()</pre>
      </td>
    </tr>
    <tr>
      <td align="right"><b>patch</b></td>
      <td>Notify that the value at (<code>x</code>) has been changed to <code>v</code>.</td>
      <td><a href="https://github.com/search?q=Array1DTracer+patch+repo%3Aalgorithm-visualizer%2Falgorithms&type=Code">Usage</a></td>
    </tr>
    <tr>
      <td colspan="3">
        <pre lang="java">Array1DTracer patch(int x, Object v)</pre>
      </td>
    </tr>
    <tr>
      <td align="right"><b>depatch</b></td>
      <td>Stop notifying that the value at (<code>x</code>) has been changed.</td>
      <td><a href="https://github.com/search?q=Array1DTracer+depatch+repo%3Aalgorithm-visualizer%2Falgorithms&type=Code">Usage</a></td>
    </tr>
    <tr>
      <td colspan="3">
        <pre lang="java">Array1DTracer depatch(int x)</pre>
      </td>
    </tr>
    <tr>
      <td align="right"><b>select</b></td>
      <td>Select (<code>x</code>).</td>
      <td><a href="https://github.com/search?q=Array1DTracer+select+repo%3Aalgorithm-visualizer%2Falgorithms&type=Code">Usage</a></td>
    </tr>
    <tr>
      <td colspan="3">
        <pre lang="java">Array1DTracer select(int x)</pre>
      </td>
    </tr>
    <tr>
      <td align="right"><b>select</b></td>
      <td>Select from (<code>sx</code>) to (<code>ex</code>).</td>
      <td><a href="https://github.com/search?q=Array1DTracer+select+repo%3Aalgorithm-visualizer%2Falgorithms&type=Code">Usage</a></td>
    </tr>
    <tr>
      <td colspan="3">
        <pre lang="java">Array1DTracer select(int sx, int ex)</pre>
      </td>
    </tr>
    <tr>
      <td align="right"><b>deselect</b></td>
      <td>Stop selecting (<code>x</code>).</td>
      <td><a href="https://github.com/search?q=Array1DTracer+deselect+repo%3Aalgorithm-visualizer%2Falgorithms&type=Code">Usage</a></td>
    </tr>
    <tr>
      <td colspan="3">
        <pre lang="java">Array1DTracer deselect(int x)</pre>
      </td>
    </tr>
    <tr>
      <td align="right"><b>deselect</b></td>
      <td>Stop selecting from (<code>sx</code>) to (<code>ex</code>).</td>
      <td><a href="https://github.com/search?q=Array1DTracer+deselect+repo%3Aalgorithm-visualizer%2Falgorithms&type=Code">Usage</a></td>
    </tr>
    <tr>
      <td colspan="3">
        <pre lang="java">Array1DTracer deselect(int sx, int ex)</pre>
      </td>
    </tr>
    <tr>
      <td align="right"><b>chart</b></td>
      <td>Synchronize data with <code>chartTracer</code>.</td>
      <td><a href="https://github.com/search?q=Array1DTracer+chart+repo%3Aalgorithm-visualizer%2Falgorithms&type=Code">Usage</a></td>
    </tr>
    <tr>
      <td colspan="3">
        <pre lang="java">Array1DTracer chart(ChartTracer chartTracer)</pre>
      </td>
    </tr>
  </tbody>
</table>
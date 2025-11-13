<div class="command-doc">
  <div class="command-header">
    <h2 class="command-name">arrayRemove</h2>
  </div>

  <div class="command-signature">
    <code><span class="return-type">BOOL</span> arrayRemove(<span class="params">arrayVarName: STRING, element: STRING</span>)</code>
  </div>

  <div class="command-description">
    <p>This command removes a specified element from an existing array-like variable (represented as a comma-separated string).</p>
    <p>The <code>arrayVarName</code> identifies the variable holding the array, and <code>element</code> is the string to be removed. If the element appears multiple times, all occurrences will be removed.</p>
  </div>

  <div class="command-section">
    <h3>Parameters</h3>
    <table class="params-table">
      <thead>
        <tr>
          <th>Name</th>
          <th>Type</th>
          <th>Required</th>
          <th>Description</th>
        </tr>
      </thead>
      <tbody>
        <tr>
          <td><code>arrayVarName</code></td>
          <td><code>STRING</code></td>
          <td>Yes</td>
          <td>The name of the variable (comma-separated string) from which the element will be removed.</td>
        </tr>
        <tr>
          <td><code>element</code></td>
          <td><code>STRING</code></td>
          <td>Yes</td>
          <td>The string element to remove from the array.</td>
        </tr>
      </tbody>
    </table>
  </div>

  <div class="command-section">
    <h3>Return Value</h3>
    <p><code>BOOL</code> - Always returns <code>TRUE</code> upon successful execution.</p>
  </div>

  <div class="command-section">
    <h3>Examples</h3>
    <div class="example">
      <h4>Removing an element from an array</h4>
      <pre><code>set("myList", "a,b,c,b");
arrayRemove("myList", "b"); // "myList" is now "a,c"</code></pre>
      <p class="example-description">Removes all occurrences of "b" from "myList".</p>
    </div>
    <div class="example">
      <h4>Removing non-existent element</h4>
      <pre><code>set("myList", "a,b,c");
arrayRemove("myList", "d"); // "myList" remains "a,b,c"</code></pre>
      <p class="example-description">If the element is not found, the array remains unchanged.</p>
    </div>
  </div>

  <div class="command-section">
    <h3>Notes</h3>
    <ul>
      <li>Both <code>arrayVarName</code> and <code>element</code> must evaluate to <code>STRING</code> types.</li>
      <li>The variable specified by <code>arrayVarName</code> must exist and ideally hold a comma-separated string. If it doesn't exist, an <code>ExecutorException</code> will be thrown.</li>
      <li>This command manipulates a string as if it were an array, based on comma delimiters.</li>
    </ul>
  </div>
</div>

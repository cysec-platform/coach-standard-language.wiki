<div class="command-doc">
  <div class="command-header">
    <h2 class="command-name">isSelected</h2>
  </div>

  <div class="command-signature">
    <code><span class="return-type">BOOL</span> isSelected(<span class="params">optionId: STRING</span>)</code>
  </div>

  <div class="command-description">
    <p>This command checks if a specific option of a question has been selected by the user.</p>
    <p>It takes an <code>optionId</code> (e.g., "q10o1") and returns <code>TRUE</code> if that option is currently selected for its respective question; otherwise, it returns <code>FALSE</code>.</p>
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
          <td><code>optionId</code></td>
          <td><code>STRING</code></td>
          <td>Yes</td>
          <td>The full ID of the option to check, typically in the format "questionIDoOptionValue".</td>
        </tr>
      </tbody>
    </table>
  </div>

  <div class="command-section">
    <h3>Return Value</h3>
    <p><code>BOOL</code> - <code>TRUE</code> if the specified option is selected, <code>FALSE</code> otherwise.</p>
  </div>

  <div class="command-section">
    <h3>Examples</h3>
    <div class="example">
      <h4>Checking a single option</h4>
      <pre><code>isSelected("q8200oTLS13") // TRUE if TLS1.3 is selected for question q8200</code></pre>
      <p class="example-description">Checks if the "TLS13" option for question "q8200" is selected.</p>
    </div>
    <div class="example">
      <h4>Using in a conditional statement</h4>
      <pre><code>if(isSelected("q10oYes"), setHidden("q20", FALSE));</code></pre>
      <p class="example-description">If "q10oYes" is selected, question "q20" becomes visible.</p>
    </div>
    <div class="example">
      <h4>Combining with logical operators</h4>
      <pre><code>or(isSelected("q8200oSSL1"), isSelected("q8200oSSL2")) : isOldSSL : set("isOldSSL", TRUE);</code></pre>
      <p class="example-description">Sets "isOldSSL" to TRUE if either SSL1 or SSL2 is selected.</p>
    </div>
  </div>

  <div class="command-section">
    <h3>Notes</h3>
    <ul>
      <li>The <code>optionId</code> must be a string.</li>
      <li>If the question corresponding to the <code>optionId</code> is currently hidden, this command will return <code>FALSE</code>, as hidden questions cannot have selected answers.</li>
      <li>The <code>optionId</code> is parsed to extract the parent question ID using a regex pattern <code>[^0-9]*[q]\\d+</code>. Ensure your option IDs adhere to this format.</li>
    </ul>
  </div>
</div>

<div class="command-doc">
  <div class="command-header">
    <h2 class="command-name">createSubcoach</h2>
  </div>

  <div class="command-signature">
    <code><span class="return-type">NULL</span> createSubcoach(<span class="params">coachId: STRING, fileIdentifier: STRING, [parentArgument: STRING]</span>)</code>
  </div>

  <div class="command-description">
    <p>This command dynamically creates and instantiates a new subcoach instance on the platform, establishing a parent-child relationship.</p>
    <p>The <code>coachId</code> refers to a coach definition (e.g., "lib-subcoach-backup") that must exist in the platform's coach directory. The <code>fileIdentifier</code> is a unique string to distinguish this specific instance of the subcoach. An optional <code>parentArgument</code> can be passed from the parent coach to the newly created subcoach.</p>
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
          <td><code>coachId</code></td>
          <td><code>STRING</code></td>
          <td>Yes</td>
          <td>The ID of the coach to be instantiated as a subcoach.</td>
        </tr>
        <tr>
          <td><code>fileIdentifier</code></td>
          <td><code>STRING</code></td>
          <td>Yes</td>
          <td>A unique string that identifies this specific instance of the subcoach (e.g., "www.test.ch"). This forms part of the subcoach's Fully Qualified Coach Name (FQCN).</td>
        </tr>
        <tr>
          <td><code>parentArgument</code></td>
          <td><code>STRING</code></td>
          <td>No</td>
          <td>An optional string argument to be passed to the newly created subcoach. This can be retrieved by the subcoach using <code>getParentArgument()</code>.</td>
        </tr>
      </tbody>
    </table>
  </div>

  <div class="command-section">
    <h3>Return Value</h3>
    <p><code>NULL</code> - The return value is not meaningful.</p>
  </div>

  <div class="command-section">
    <h3>Examples</h3>
    <div class="example">
      <h4>Creating a subcoach with a unique identifier</h4>
      <pre><code>createSubcoach("lib-subcoach-backup", "www.test.ch");</code></pre>
      <p class="example-description">Instantiates a subcoach named "lib-subcoach-backup" with the instance identifier "www.test.ch".</p>
    </div>
    <div class="example">
      <h4>Creating a subcoach passing a parent argument</h4>
      <pre><code>createSubcoach("protocol-coach", "connection1", "HTTPS");</code></pre>
      <p class="example-description">Creates a "protocol-coach" instance "connection1" and passes "HTTPS" as an argument. The subcoach can then retrieve "HTTPS" using <code>getParentArgument()</code>.</p>
    </div>
  </div>

  <div class="command-section">
    <h3>Notes</h3>
    <ul>
      <li>If the <code>coachId</code> does not correspond to an existing coach definition in the platform, an <code>ExecutorException</code> will be thrown.</li>
      <li>The <code>fileIdentifier</code> is used to construct the Fully Qualified Coach Name (FQCN) of the subcoach instance (e.g., <code>parentCoachId.coachId.fileIdentifier</code>). This FQCN ensures uniqueness.</li>
      <li>This command also sets the parent link, allowing the newly created subcoach to interact with its parent's context.</li>
      <li>Errors during subcoach creation (e.g., if the coach ID is invalid in the CAL) are logged at <code>SEVERE</code> level.</li>
    </ul>
  </div>
</div>

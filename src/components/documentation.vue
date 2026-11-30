<template>
  <div class="hlx-select-documentation">
    <h1 class="component-heading">Select and Lookup Component</h1>
    <p class="component-description">
      HlxSelect is a reusable Vue 3 component for searching and selecting records from a list.
      It supports Lookup and Dropdown selection, local and API-based records, dependent selections,
      validation, keyboard navigation, and a selected-record details card.
    </p>
    <divider :position="'horizontal'" :space="'20px'" />

    <!-- 1. Basic Usage -->
    <h2 class="component-side-heading">1. Basic Usage</h2>
    <p class="component-description">
      Import and register HlxSelect, then provide an array of objects through the options prop.
      The selected record's unique value is available through v-model.
    </p>
    <div class="component-example">
      <div class="example-body">
        <p>Provide <code>options</code>, <code>value-key</code>, and <code>display-key</code> to configure the component.</p>
      </div>
      <div class="example-footer">
        <span id="basic-usage-icon" class="icon" @click="showCode('basic-usage')"><i class="icon-code-regular"></i></span>
      </div>
    </div>
    <div id="basic-usage" class="source-code" style="display: none">
      <section class="example-source-wrapper"><div class="source">
        <CodeEditor :id="'editor-basic'" :display_language="false" :value="examples.basicUsage" :read_only="true" :theme="editor_theme" :languages="editor_languages" />
      </div></section>
    </div>
    <ul>
      <li><code>options</code> provides the records displayed in the component.</li>
      <li><code>label</code> specifies the floating field label.</li>
      <li><code>value-key</code> identifies the unique value returned through v-model.</li>
      <li><code>display-key</code> identifies the text displayed for each record.</li>
      <li>v-model receives the selected record's unique value, not the complete object.</li>
      <li>The complete selected record is available through the <code>select</code> event.</li>
    </ul>

    <!-- 2. Lookup Selection -->
    <h2 class="component-side-heading">2. Lookup Selection</h2>
    <p class="component-description">
      Lookup is the default selection type. It allows users to search records by entering text.
      The component initially displays no records until the user enters a search value.
    </p>
    <div class="component-example">
      <div class="example-body"><p>Use Lookup when users need to search through records.</p></div>
      <div class="example-footer"><span id="lookup-selection-icon" class="icon" @click="showCode('lookup-selection')"><i class="icon-code-regular"></i></span></div>
    </div>
    <div id="lookup-selection" class="source-code" style="display: none"><section class="example-source-wrapper"><div class="source">
      <CodeEditor :id="'editor-lookup'" :display_language="false" :value="examples.lookup" :read_only="true" :theme="editor_theme" :languages="editor_languages" />
    </div></section></div>
    <ul>
      <li>Search records using the input field.</li><li>Display matching records.</li>
      <li>Select a record from the filtered results.</li><li>Return the selected record's unique value through v-model.</li>
      <li>Emit the search text through the <code>search</code> event.</li>
    </ul>

    <!-- 3. Dropdown Selection -->
    <h2 class="component-side-heading">3. Dropdown Selection</h2>
    <p class="component-description">Use <code>selection-type="dropdown"</code> to display a dropdown instead of the default lookup.</p>
    <div class="component-example"><div class="example-body"><p>Dropdown can be configured with or without search.</p></div>
      <div class="example-footer"><span id="dropdown-selection-icon" class="icon" @click="showCode('dropdown-selection')"><i class="icon-code-regular"></i></span></div>
    </div>
    <div id="dropdown-selection" class="source-code" style="display: none"><section class="example-source-wrapper"><div class="source">
      <CodeEditor :id="'editor-dropdown'" :display_language="false" :value="examples.dropdown" :read_only="true" :theme="editor_theme" :languages="editor_languages" />
    </div></section></div>
    <h3>Dropdown Without Search</h3>
    <p class="component-description">Set <code>search-enabled</code> to false to display all available records when the dropdown opens.</p>
    <div class="component-example"><div class="example-body"><p>The input becomes read-only and the clear icon is hidden for a non-searchable dropdown.</p></div>
      <div class="example-footer"><span id="dropdown-no-search-icon" class="icon" @click="showCode('dropdown-no-search')"><i class="icon-code-regular"></i></span></div>
    </div>
    <div id="dropdown-no-search" class="source-code" style="display: none"><section class="example-source-wrapper"><div class="source">
      <CodeEditor :id="'editor-dropdown-no-search'" :display_language="false" :value="examples.dropdownNoSearch" :read_only="true" :theme="editor_theme" :languages="editor_languages" />
    </div></section></div>
    <ul>
      <li>Displays the dropdown arrow and opens or closes the options list.</li>
      <li>Displays all available records when search is disabled.</li>
      <li>Makes the input read-only when search is disabled.</li>
      <li>Hides the clear icon for a non-searchable dropdown.</li>
    </ul>

    <!-- 4. Clearable Selection -->
    <h2 class="component-side-heading">4. Clearable Selection</h2>
    <p class="component-description">Set <code>clearable</code> to true to enable clearing. It is enabled by default.</p>
    <div class="component-example"><div class="example-body"><p>The selected record can be cleared using the clear icon.</p></div>
      <div class="example-footer"><span id="clearable-icon" class="icon" @click="showCode('clearable')"><i class="icon-code-regular"></i></span></div>
    </div>
    <div id="clearable" class="source-code" style="display: none"><section class="example-source-wrapper"><div class="source">
      <CodeEditor :id="'editor-clearable'" :display_language="false" :value="examples.clearable" :read_only="true" :theme="editor_theme" :languages="editor_languages" />
    </div></section></div>
    <ul>
      <li>Displays the clear icon when a record is selected.</li><li>Clicking the icon clears the selected record and updates the model value to null.</li>
      <li>Emits the <code>clear</code> event and the <code>search</code> event with an empty string.</li>
      <li>Focuses the input after clearing and performs required validation when enabled.</li>
      <li>The clear icon is hidden when disabled, read-only, or configured as a non-searchable dropdown.</li>
    </ul>

    <!-- 5. Secondary Fields -->
    <h2 class="component-side-heading">5. Secondary Fields</h2>
    <p class="component-description">Secondary fields display additional information below the primary record name. Use <code>secondary-key</code> to specify one or multiple fields.</p>
    <div class="component-example"><div class="example-body"><p>Secondary information can include email, city, and status.</p></div>
      <div class="example-footer"><span id="secondary-fields-icon" class="icon" @click="showCode('secondary-fields')"><i class="icon-code-regular"></i></span></div>
    </div>
    <div id="secondary-fields" class="source-code" style="display: none"><section class="example-source-wrapper"><div class="source">
      <CodeEditor :id="'editor-secondary'" :display_language="false" :value="examples.secondary" :read_only="true" :theme="editor_theme" :languages="editor_languages" />
    </div></section></div>
    <ul>
      <li>Supports a single secondary field or an array of fields.</li><li>Displays a status indicator for a field named <code>status</code>.</li>
      <li>Uses <code>secondary-fallback</code> when a secondary field has no value.</li><li>Displays separators between secondary field values.</li>
    </ul>
    <h3>Secondary Field Fallback</h3>
    <div class="component-example"><div class="example-body"><p>Configure a fallback message for missing secondary values.</p></div>
      <div class="example-footer"><span id="secondary-fallback-icon" class="icon" @click="showCode('secondary-fallback')"><i class="icon-code-regular"></i></span></div>
    </div>
    <div id="secondary-fallback" class="source-code" style="display: none"><section class="example-source-wrapper"><div class="source">
      <CodeEditor :id="'editor-secondary-fallback'" :display_language="false" :value="examples.secondaryFallback" :read_only="true" :theme="editor_theme" :languages="editor_languages" />
    </div></section></div>

    <!-- 6. Search Configuration -->
    <h2 class="component-side-heading">6. Search Configuration</h2>
    <p class="component-description">By default, the component searches using the display field and configured secondary fields. Use <code>search-keys</code> to specify exactly which fields should be searched.</p>
    <div class="component-example"><div class="example-body"><p>Search can be limited to selected fields, including nested properties.</p></div>
      <div class="example-footer"><span id="search-configuration-icon" class="icon" @click="showCode('search-configuration')"><i class="icon-code-regular"></i></span></div>
    </div>
    <div id="search-configuration" class="source-code" style="display: none"><section class="example-source-wrapper"><div class="source">
      <CodeEditor :id="'editor-search'" :display_language="false" :value="examples.search" :read_only="true" :theme="editor_theme" :languages="editor_languages" />
    </div></section></div>
    <ul>
      <li>Searches across all configured search fields.</li><li>Supports nested object properties and case-insensitive matching.</li>
      <li>Uses <code>search-keys</code> instead of default display and secondary fields when provided.</li>
      <li>Converts object values into JSON strings before searching.</li>
    </ul>

    <!-- 7. Nested Object Properties -->
    <h2 class="component-side-heading">7. Nested Object Properties</h2>
    <p class="component-description">The component supports nested object properties using dot notation in value-key, display-key, secondary-key, and search-keys.</p>
    <div class="component-example"><div class="example-body"><p>Use paths such as <code>account.id</code> and <code>contact.email</code>.</p></div>
      <div class="example-footer"><span id="nested-properties-icon" class="icon" @click="showCode('nested-properties')"><i class="icon-code-regular"></i></span></div>
    </div>
    <div id="nested-properties" class="source-code" style="display: none"><section class="example-source-wrapper"><div class="source">
      <CodeEditor :id="'editor-nested'" :display_language="false" :value="examples.nested" :read_only="true" :theme="editor_theme" :languages="editor_languages" />
    </div></section></div>
    <p class="component-description">The component uses its <code>getFieldValue()</code> method to access nested properties.</p>

    <!-- 8. Sorting -->
    <h2 class="component-side-heading">8. Sorting</h2>
    <p class="component-description">Use <code>sort-key</code> to identify the field and <code>sort-direction</code> to choose the sorting order.</p>
    <div class="component-example"><div class="example-body"><p>Sorting supports ascending and descending order.</p></div>
      <div class="example-footer"><span id="sorting-icon" class="icon" @click="showCode('sorting')"><i class="icon-code-regular"></i></span></div>
    </div>
    <div id="sorting" class="source-code" style="display: none"><section class="example-source-wrapper"><div class="source">
      <CodeEditor :id="'editor-sorting'" :display_language="false" :value="examples.sorting" :read_only="true" :theme="editor_theme" :languages="editor_languages" />
    </div></section></div>
    <p><strong>Accepted directions:</strong> <code>asc</code> – ascending order; <code>desc</code> – descending order.</p>
    <ul><li>Sorting is applied to filtered records.</li><li>Supports string and numeric-like values.</li><li>Uses numeric-aware, case-insensitive string comparison.</li><li>Does not modify the original options array.</li></ul>

    <!-- 9. Disabled and Read-Only States -->
    <h2 class="component-side-heading">9. Disabled and Read-Only States</h2>
    <h3>Disabled Component</h3><p class="component-description">Set <code>disabled</code> to true to prevent interaction.</p>
    <div class="component-example"><div class="example-body"><p>Disabled components cannot be opened or interacted with.</p></div>
      <div class="example-footer"><span id="disabled-component-icon" class="icon" @click="showCode('disabled-component')"><i class="icon-code-regular"></i></span></div></div>
    <div id="disabled-component" class="source-code" style="display: none"><section class="example-source-wrapper"><div class="source"><CodeEditor :id="'editor-disabled'" :display_language="false" :value="examples.disabled" :read_only="true" :theme="editor_theme" :languages="editor_languages" /></div></section></div>
    <h3>Read-Only Component</h3><p class="component-description">Set <code>readonly</code> to true to prevent users from changing the selected record.</p>
    <div class="component-example"><div class="example-body"><p>Read-only mode preserves the current selection.</p></div>
      <div class="example-footer"><span id="readonly-component-icon" class="icon" @click="showCode('readonly-component')"><i class="icon-code-regular"></i></span></div></div>
    <div id="readonly-component" class="source-code" style="display: none"><section class="example-source-wrapper"><div class="source"><CodeEditor :id="'editor-readonly'" :display_language="false" :value="examples.readonly" :read_only="true" :theme="editor_theme" :languages="editor_languages" /></div></section></div>
    <h3>Disabled Options</h3><p class="component-description">Use <code>disabled-key</code> and <code>disabled-reason-key</code> to mark records as unavailable and explain why.</p>
    <div class="component-example"><div class="example-body"><p>Disabled options cannot be selected and are skipped during keyboard navigation.</p></div>
      <div class="example-footer"><span id="disabled-options-icon" class="icon" @click="showCode('disabled-options')"><i class="icon-code-regular"></i></span></div></div>
    <div id="disabled-options" class="source-code" style="display: none"><section class="example-source-wrapper"><div class="source"><CodeEditor :id="'editor-disabled-options'" :display_language="false" :value="examples.disabledOptions" :read_only="true" :theme="editor_theme" :languages="editor_languages" /></div></section></div>
    <ul><li>Disabled components cannot be opened or interacted with.</li><li>Read-only components prevent selection changes.</li><li>Disabled options cannot be selected and are skipped during keyboard navigation.</li><li>The disabled reason is displayed when the configured reason field contains a value.</li></ul>

    <!-- 10. Dependent Selections -->
    <h2 class="component-side-heading">10. Dependent Selections</h2>
    <p class="component-description">Dependent selection filters records based on values selected in parent components.</p>
    <h3>Single Dependency</h3>
    <div class="component-example"><div class="example-body"><p>Configure one parent-child relationship using <code>dependency</code>.</p></div>
      <div class="example-footer"><span id="single-dependency-icon" class="icon" @click="showCode('single-dependency')"><i class="icon-code-regular"></i></span></div></div>
    <div id="single-dependency" class="source-code" style="display: none"><section class="example-source-wrapper"><div class="source"><CodeEditor :id="'editor-single-dependency'" :display_language="false" :value="examples.singleDependency" :read_only="true" :theme="editor_theme" :languages="editor_languages" /></div></section></div>
    <h3>Multiple Dependencies</h3>
    <div class="component-example"><div class="example-body"><p>Configure multiple parent-child relationships using <code>dependencies</code>.</p></div>
      <div class="example-footer"><span id="multiple-dependencies-icon" class="icon" @click="showCode('multiple-dependencies')"><i class="icon-code-regular"></i></span></div></div>
    <div id="multiple-dependencies" class="source-code" style="display: none"><section class="example-source-wrapper"><div class="source"><CodeEditor :id="'editor-multiple-dependencies'" :display_language="false" :value="examples.multipleDependencies" :read_only="true" :theme="editor_theme" :languages="editor_languages" /></div></section></div>
    <h3>Dependency Operators</h3>
    <ul><li><code>AND</code> – a record must match every configured dependency.</li><li><code>OR</code> – a record must match at least one configured dependency.</li><li><code>equals</code> – matches an equal value.</li><li><code>notEquals</code> – matches a different value.</li></ul>
    <h3>Dependency Message</h3><p class="component-description">Use <code>dependency-text</code> to customize the message shown when a required parent selection is missing.</p>
    <div class="component-example"><div class="example-body"><p>Example dependency message configuration.</p></div>
      <div class="example-footer"><span id="dependency-message-icon" class="icon" @click="showCode('dependency-message')"><i class="icon-code-regular"></i></span></div></div>
    <div id="dependency-message" class="source-code" style="display: none"><section class="example-source-wrapper"><div class="source"><CodeEditor :id="'editor-dependency-message'" :display_language="false" :value="examples.dependencyMessage" :read_only="true" :theme="editor_theme" :languages="editor_languages" /></div></section></div>
    <ul><li>Filters records according to configured parent values.</li><li>Supports single and multiple dependencies with AND/OR combinations.</li><li>Disables the component when required parent selections are missing.</li><li>Displays the configured dependency message when parent selections are missing.</li><li>Clears an existing selection when it no longer matches dependency conditions.</li></ul>

    <!-- 11. Validation and Error Handling -->
    <h2 class="component-side-heading">11. Validation and Error Handling</h2>
    <h3>Required Validation</h3><p class="component-description">Set <code>required</code> to true to make selection mandatory.</p>
    <div class="component-example"><div class="example-body"><p>Required validation displays a message when no record is selected.</p></div>
      <div class="example-footer"><span id="required-validation-icon" class="icon" @click="showCode('required-validation')"><i class="icon-code-regular"></i></span></div></div>
    <div id="required-validation" class="source-code" style="display: none"><section class="example-source-wrapper"><div class="source"><CodeEditor :id="'editor-required'" :display_language="false" :value="examples.required" :read_only="true" :theme="editor_theme" :languages="editor_languages" /></div></section></div>
    <h3>External Error</h3><p class="component-description">Use <code>error</code>, <code>custom-error</code>, and <code>error-message</code> to control the error state and message externally.</p>
    <div class="component-example"><div class="example-body"><p>External validation messages can be customized.</p></div>
      <div class="example-footer"><span id="external-error-icon" class="icon" @click="showCode('external-error')"><i class="icon-code-regular"></i></span></div></div>
    <div id="external-error" class="source-code" style="display: none"><section class="example-source-wrapper"><div class="source"><CodeEditor :id="'editor-external-error'" :display_language="false" :value="examples.externalError" :read_only="true" :theme="editor_theme" :languages="editor_languages" /></div></section></div>
    <h3>Programmatic Validation</h3><p class="component-description">Use a component reference to call <code>validate()</code>. It returns true when validation passes and false when a required selection is missing.</p>
    <div class="component-example"><div class="example-body"><p>Call validate from a parent component method.</p></div>
      <div class="example-footer"><span id="programmatic-validation-icon" class="icon" @click="showCode('programmatic-validation')"><i class="icon-code-regular"></i></span></div></div>
    <div id="programmatic-validation" class="source-code" style="display: none"><section class="example-source-wrapper"><div class="source"><CodeEditor :id="'editor-programmatic'" :display_language="false" :value="examples.programmaticValidation" :read_only="true" :theme="editor_theme" :languages="editor_languages" /></div></section></div>
    <p>The component also handles invalid selections when the selected record is no longer available in the local options.</p>

 

    <!-- 19. Events Reference -->
    <h2 class="component-side-heading">19. Events Reference</h2>
    <table class="documentation-table"><thead><tr><th>Event</th><th>Description</th><th>Payload</th></tr></thead><tbody>
      <tr><td>update:modelValue</td><td>Updates the selected unique value.</td><td>Selected value or null</td></tr>
      <tr><td>select</td><td>Emits the complete selected record.</td><td>Selected record object</td></tr>
      <tr><td>clear</td><td>Emits when the selection is cleared.</td><td>None</td></tr>
      <tr><td>search</td><td>Emits whenever the search text changes.</td><td>Search text</td></tr>
      <tr><td>retry</td><td>Emits when retry is clicked in the details card.</td><td>Selected record object</td></tr>
    </tbody></table>
    <h3>Event Example</h3>
    <div class="component-example"><div class="example-body"><p>Listen for selection, clear, search, and retry events.</p></div>
      <div class="example-footer"><span id="event-example-icon" class="icon" @click="showCode('event-example')"><i class="icon-code-regular"></i></span></div></div>
    <div id="event-example" class="source-code" style="display: none"><section class="example-source-wrapper"><div class="source"><CodeEditor :id="'editor-events'" :display_language="false" :value="examples.events" :read_only="true" :theme="editor_theme" :languages="editor_languages" /></div></section></div>


    <divider :position="'horizontal'" :space="'20px'" />
  </div>
</template>

<script>
import CodeEditor from "./utils/CodeEditor.vue";

export default {
  components: { CodeEditor },

  data() {
    return {
      editor_theme: "light",
      editor_languages: [
        ["Javascript", "Vue"],
        ["javascript", "JS"],
        ["python", "Python"],
      ],
      examples: {
        basicUsage: `<template>
  <HlxSelect
    v-model="selectedCustomerId"
    :options="customers"
    label="Customer"
    value-key="id"
    display-key="name"
  />
</template>

<script>
import HlxSelect from "@/components/hlxselect.vue";

export default {
  components: { HlxSelect },
  data() {
    return {
      selectedCustomerId: null,
      customers: [
        { id: 1, name: "BAC Technologies" },
        { id: 2, name: "ABC Solutions" },
        { id: 3, name: "XYZ Technologies" }
      ]
    };
  }
};
<\/script>`,
        lookup: `<HlxSelect
  v-model="selectedCustomerId"
  selection-type="lookup"
  label="Customer Lookup"
  placeholder="Search customers"
  :options="customers"
  value-key="id"
  display-key="name"
  :search-enabled="true"
/>`,
        dropdown: `<HlxSelect
  v-model="selectedLanguage"
  selection-type="dropdown"
  label="Language"
  :options="languages"
  value-key="id"
  display-key="name"
/>`,
        dropdownNoSearch: `<HlxSelect
  v-model="selectedLanguage"
  selection-type="dropdown"
  label="Language"
  :options="languages"
  value-key="id"
  display-key="name"
  :search-enabled="false"
/>`,
        clearable: `<HlxSelect
  v-model="selectedCustomerId"
  label="Customer"
  :options="customers"
  clearable
/>`,
        secondary: `<HlxSelect
  v-model="selectedCustomerId"
  label="Customer"
  :options="customers"
  value-key="id"
  display-key="name"
  :secondary-key="['email', 'city', 'status']"
/>`,
        secondaryFallback: `<HlxSelect
  v-model="selectedCustomerId"
  :options="customers"
  display-key="name"
  :secondary-key="['email', 'city']"
  secondary-fallback="Not available"
/>`,
        search: `<HlxSelect
  v-model="selectedCustomerId"
  :options="customers"
  display-key="name"
  :secondary-key="['email']"
  :search-keys="['name', 'email', 'city']"
/>`,
        nested: `const customers = [
  {
    account: { id: 101, name: "BAC Technologies" },
    contact: { email: "bac@example.com" }
  },
  {
    account: { id: 102, name: "ABC Solutions" },
    contact: { email: "abc@example.com" }
  }
];

<HlxSelect
  v-model="selectedCustomerId"
  :options="customers"
  value-key="account.id"
  display-key="account.name"
  secondary-key="contact.email"
  :search-keys="['account.name', 'contact.email']"
/>`,
        sorting: `<HlxSelect
  v-model="selectedCustomerId"
  :options="customers"
  display-key="name"
  sort-key="name"
  sort-direction="asc"
/>`,
        disabled: `<HlxSelect
  v-model="selectedCustomerId"
  :options="customers"
  label="Customer"
  disabled
/>`,
        readonly: `<HlxSelect
  v-model="selectedCustomerId"
  :options="customers"
  label="Customer"
  readonly
/>`,
        disabledOptions: `<HlxSelect
  v-model="selectedCustomerId"
  :options="customers"
  display-key="name"
  disabled-key="disabled"
  disabled-reason-key="disabledReason"
/>

// Example record
{
  id: 2,
  name: "ABC Solutions",
  disabled: true,
  disabledReason: "Account is inactive"
}`,
        singleDependency: `<HlxSelect
  v-model="selectedState"
  :options="states"
  display-key="name"
  :dependency="{
    parentKey: 'countryId',
    parentValue: selectedCountryId,
    operator: 'equals'
  }"
/>`,
        multipleDependencies: `<HlxSelect
  v-model="selectedProject"
  :options="projects"
  display-key="name"
  :dependencies="[
    {
      parentKey: 'organizationId',
      parentValue: selectedOrganizationId,
      operator: 'equals'
    },
    {
      parentKey: 'departmentId',
      parentValue: selectedDepartmentId,
      operator: 'equals'
    }
  ]"
  dependency-operator="AND"
/>`,
        dependencyMessage: `<HlxSelect
  v-model="selectedState"
  :options="states"
  :dependency="stateDependency"
  dependency-text="Please select a country first"
/>`,
        required: `<HlxSelect
  v-model="selectedLanguage"
  :options="languages"
  label="Language"
  required
/>`,
        externalError: `<HlxSelect
  v-model="selectedLanguage"
  :options="languages"
  label="Language"
  :error="showError"
  custom-error="Please select a valid language"
  error-message="Please select a record"
/>`,
        programmaticValidation: `<template>
  <HlxSelect
    ref="languageSelect"
    v-model="selectedLanguage"
    :options="languages"
    required
  />
  <button @click="validateLanguage">Validate</button>
</template>

<script>
export default {
  methods: {
    validateLanguage() {
      const isValid = this.$refs.languageSelect.validate();
      console.log(isValid);
    }
  }
};
<\/script>`,
        card: `<HlxSelect
  v-model="selectedCustomerId"
  :options="customers"
  display-key="name"
  show-card
  :card-fields="[
    { key: 'email', label: 'Email' },
    { key: 'city', label: 'City' },
    { key: 'status', label: 'Status', format: 'status' },
    { key: 'amount', label: 'Amount', format: 'currency' }
  ]"
  :card-columns="2"
/>`,
        cardColumns: `<HlxSelect
  v-model="selectedCustomerId"
  :options="customers"
  show-card
  :card-fields="customerCardFields"
  :card-columns="3"
/>`,
        cardStates: `<HlxSelect
  v-model="selectedCustomerId"
  :options="customers"
  show-card
  :card-fields="customerCardFields"
  :card-loading="cardLoading"
  card-loading-text="Loading customer details..."
  :card-error="cardError"
  card-error-message="Unable to load customer details"
  retry-text="Retry"
  empty-card-text="No customer details available"
  @retry="retryCustomerDetails"
/>`,
        pagination: `<HlxSelect
  v-model="selectedCustomerId"
  :options="customers"
  display-key="name"
  :page-size="5"
/>`,
        api: `<HlxSelect
  v-model="selectedCustomerId"
  label="Customer"
  :api-enabled="true"
  api-url="/api/customers"
  value-key="id"
  display-key="name"
  :search-enabled="true"
/>`,
        apiResponse: `<HlxSelect
  v-model="selectedCustomerId"
  :api-enabled="true"
  api-url="/api/customers"
  api-response-key="data.customers"
  value-key="id"
  display-key="name"
/>`,
        loadingEmpty: `<HlxSelect
  v-model="selectedCustomerId"
  :options="customers"
  :loading="loading"
  loading-text="Loading customers..."
  no-options-text="No customers available"
  empty-text="No matching customers found"
  dependency-text="Select a parent record first"
/>`,
        methods: `<template>
  <HlxSelect
    ref="customerSelect"
    v-model="selectedCustomerId"
    :options="customers"
  />
  <button @click="clearCustomer">Clear</button>
  <button @click="resetCustomer">Reset</button>
</template>

<script>
export default {
  methods: {
    clearCustomer() {
      this.$refs.customerSelect.clearSelection();
    },
    resetCustomer() {
      this.$refs.customerSelect.reset();
    }
  }
};
<\/script>`,
        events: `<HlxSelect
  v-model="selectedCustomerId"
  :options="customers"
  @select="handleSelect"
  @clear="handleClear"
  @search="handleSearch"
  @retry="retryDetails"
/>

// Example methods
methods: {
  handleSelect(record) {
    console.log("Selected Record:", record);
  },
  handleClear() {
    console.log("Selection Cleared");
  },
  handleSearch(searchText) {
    console.log("Search Text:", searchText);
  },
  retryDetails(record) {
    console.log("Retry Details:", record);
  }
}`,
        recordCreation: `<template>
  <HlxSelect
    v-model="selectedUserId"
    selection-type="lookup"
    label="Search Users"
    api-url="http://localhost:5000/api/users"
    :api-enabled="true"
    api-response-key="users"
    display-key="name"
    value-key="_id"
    :options="[]"
    :search-keys="['name']"
    :show-card="true"
    :card-fields="[
      { key: 'name', label: 'Name' },
      { key: 'email', label: 'Email' },
      { key: 'role', label: 'Role' },
      { key: 'isActive', label: 'Active' },
      { key: 'addedDate', label: 'Added Date' }
    ]"
    :create-enabled="true"
    create-api-url="http://localhost:5000/api/users"
    create-response-key="data"
    :create-fields="createUserFields"
    @created="handleUserCreated"
  />
</template>

<script>
export default {
  data() {
    return {
      selectedUserId: null,
      createUserFields: [
        { key: "name", label: "Name", type: "text", required: true, placeholder: "Enter user name" },
        { key: "email", label: "Email", type: "email", required: true, placeholder: "Enter email address" },
        {
          key: "role", label: "Role", type: "select", required: true,
          placeholder: "Select role",
          options: [
            { label: "Admin", value: "admin" },
            { label: "User", value: "user" },
            { label: "Manager", value: "manager" }
          ]
        },
        {
          key: "isActive", label: "Active Status", type: "select", required: true,
          placeholder: "Select status",
          options: [
            { label: "Active", value: true },
            { label: "Inactive", value: false }
          ]
        },
        { key: "addedDate", label: "Added Date", type: "date", required: true }
      ]
    };
  },
  methods: {
    handleUserCreated(user) {
      console.log("New user created:", user);
    }
  }
};
<\/script>`
      }
    };
  },

  methods: {
    showCode(val) {
      const icon = document.getElementById(val + "-icon");
      const source = document.getElementById(val);
      if (!icon || !source) return;

      icon.classList.toggle("active-icon");
      source.style.display = source.style.display === "none" ? "block" : "none";
    }
  }
};
</script>

<style scoped>
.hlx-select-documentation {
  width: 100%;
  color: #333;
  line-height: 1.6;
}
.component-heading {
  margin: 0 0 10px;
  font-size: 26px;
  font-weight: 600;
}
.component-side-heading {
  margin: 28px 0 10px;
  font-size: 20px;
  font-weight: 600;
}
.component-description {
  margin: 8px 0 14px;
  color: #555;
}
.component-example {
  margin: 14px 0;
  border: 1px solid #e2e2e2;
  border-radius: 6px;
}
.example-body {
  padding: 16px;
}
.example-body p {
  margin: 0;
}
.example-footer {
  display: flex;
  justify-content: flex-end;
  padding: 8px 12px;
  border-top: 1px solid #e2e2e2;
}
.icon {
  cursor: pointer;
  padding: 4px 8px;
}
.active-icon {
  color: #25865a;
}
.source-code {
  margin: 10px 0 18px;
}
.documentation-table {
  width: 100%;
  border-collapse: collapse;
  margin: 12px 0 20px;
  font-size: 14px;
}
.documentation-table th,
.documentation-table td {
  padding: 10px 12px;
  border: 1px solid #dedede;
  text-align: left;
  vertical-align: top;
}
.documentation-table th {
  background: #f5f5f5;
  font-weight: 600;
}
.table-scroll {
  width: 100%;
  overflow-x: auto;
}
ul {
  padding-left: 22px;
}
li {
  margin: 5px 0;
}
h3 {
  margin: 18px 0 8px;
  font-size: 16px;
}
</style>

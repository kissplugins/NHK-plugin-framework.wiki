<head></head><h1 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">Architectural Guide for WordPress Plugins with External Data Dependencies</h1><h2 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">Overview</h2><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">This guide provides battle-tested architectural patterns for WordPress plugins that integrate with third-party APIs, web scraping, or external data sources. These patterns emerged from real-world production issues including API rate limits, timeout failures, and UI state inconsistencies.</p><h2 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">Quick Start Decision Tree</h2><pre style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><code>Is your plugin...
├── Reading data only? → Start with Section 2 (Repository Pattern)
├── Managing complex states? → Start with Section 1 (State Machine)
├── Mission-critical? → Start with Section 3 (Contract Testing)
└── Already broken? → Start with Section 5 (Debugging Tools)
</code></pre><h2 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">1. State Management Architecture</h2><h3 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">The Problem Space</h3><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">WordPress plugins managing external data face unique challenges:</p><ul style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><li>Multiple asynchronous operations with interdependent states</li><li>UI components that must reflect accurate data status</li><li>Recovery from partial failures without data corruption</li><li>Debugging production issues without reproducible steps</li><li>Race conditions between AJAX calls and state updates</li></ul><h3 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">Implementation Pattern: Event-Sourced State Machine</h3><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><strong>Core Components:</strong></p><pre style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><code>StateManager (Orchestrator)
├── StateMachine (Rules Engine)
├── EventStore (Audit Log)
├── StateSnapshot (Recovery Points)
└── TransitionValidator (Data Integrity)
</code></pre><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><strong>Actionable Implementation Steps:</strong></p><ul style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><li>Define explicit state enums for each entity type (e.g., PENDING, FETCHING, PROCESSING, READY, ERROR, RETRY)</li><li>Create a state transition matrix defining legal transitions with guards</li><li>Log every state change as an immutable event with context (user, timestamp, trigger, previous state)</li><li>Implement state snapshots at configurable intervals (every N transitions or time period)</li><li>Add transition hooks for side effects (cache clearing, UI updates, notification sending)</li><li>Build replay capability from event history for debugging</li><li>Create WP-CLI commands for state inspection and manual transitions</li><li>Store state in WordPress transients with proper expiration and fallback to database</li><li>Implement state reconciliation on plugin activation/upgrade</li><li>Add optimistic locking to prevent concurrent state modifications</li><li>Create state visualization tools for admin dashboard</li></ul><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><strong>WordPress-Specific Considerations:</strong></p><ul style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><li>Use<span class="Apple-converted-space"> </span><code>wp_schedule_single_event()</code><span class="Apple-converted-space"> </span>for delayed state transitions</li><li>Leverage<span class="Apple-converted-space"> </span><code>shutdown</code><span class="Apple-converted-space"> </span>hook for state persistence</li><li>Integrate with WordPress admin notices for state error reporting</li><li>Use<span class="Apple-converted-space"> </span><code>wp_doing_ajax()</code><span class="Apple-converted-space"> </span>to handle AJAX-specific state logic</li><li>Implement<span class="Apple-converted-space"> </span><code>wp_die()</code><span class="Apple-converted-space"> </span>handlers for graceful state failure</li></ul><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><strong>Example State Definition:</strong></p><pre style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><code class="language-php">enum DataState: string {
    case IDLE = 'idle';
    case FETCHING = 'fetching';
    case PROCESSING = 'processing';
    case READY = 'ready';
    case ERROR = 'error';
    case RETRY_PENDING = 'retry_pending';
    
    public function canTransitionTo(self $newState): bool {
        return match($this) {
            self::IDLE =&gt; in_array($newState, [self::FETCHING]),
            self::FETCHING =&gt; in_array($newState, [self::PROCESSING, self::ERROR, self::RETRY_PENDING]),
            self::PROCESSING =&gt; in_array($newState, [self::READY, self::ERROR]),
            self::ERROR =&gt; in_array($newState, [self::RETRY_PENDING, self::IDLE]),
            self::RETRY_PENDING =&gt; in_array($newState, [self::FETCHING, self::IDLE]),
            self::READY =&gt; in_array($newState, [self::IDLE, self::FETCHING]),
        };
    }
}
</code></pre><h2 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">2. External Data Integration Layer</h2><h3 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">The Problem Space</h3><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">Direct API calls from WordPress plugins create:</p><ul style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><li>Cascading failures affecting user experience</li><li>Difficult debugging of third-party issues</li><li>No fallback when external services fail</li><li>Inconsistent error handling across the codebase</li><li>Memory exhaustion from large responses</li><li>Blocking operations that freeze the admin interface</li></ul><h3 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">Implementation Pattern: Repository Pattern with Circuit Breaker</h3><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><strong>Core Components:</strong></p><pre style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><code>DataRepository (Interface)
├── PrimarySource (API/Scraping)
├── FallbackSource (Cache/Alternative)
├── CircuitBreaker (Failure Protection)
├── RateLimiter (Compliance)
├── ResponseValidator (Data Quality)
└── StreamProcessor (Memory Management)
</code></pre><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><strong>Actionable Implementation Steps:</strong></p><ul style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><li>Create abstract<span class="Apple-converted-space"> </span><code>ExternalDataSource</code><span class="Apple-converted-space"> </span>interface with standard methods (fetch, validate, transform)</li><li>Implement multiple data source adapters (API, GraphQL, REST, Scraping, RSS, WebSocket)</li><li>Add circuit breaker that tracks failure rates per source with configurable thresholds</li><li>Implement automatic fallback chain with configurable priorities and health scores</li><li>Create rate limiting with token bucket or sliding window algorithms</li><li>Add response validation against JSON schemas or contracts with detailed error reporting</li><li>Implement multi-tier caching (memory → transient → database → file)</li><li>Build mock data sources for development and testing with realistic delays</li><li>Add health checks that probe each data source with lightweight requests</li><li>Create admin UI for monitoring source health and manual source switching</li><li>Log all external requests with timing, response codes, and payload sizes</li><li>Implement webhook receivers for push-based updates with signature validation</li><li>Add streaming support for large datasets to prevent memory issues</li><li>Implement request deduplication to prevent redundant API calls</li><li>Create request queuing system for batch processing</li></ul><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><strong>WordPress-Specific Considerations:</strong></p><ul style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><li>Use<span class="Apple-converted-space"> </span><code>wp_remote_request()</code><span class="Apple-converted-space"> </span>with proper timeout and SSL verification</li><li>Leverage<span class="Apple-converted-space"> </span><code>pre_http_request</code><span class="Apple-converted-space"> </span>filter for request mocking and modification</li><li>Store credentials in<span class="Apple-converted-space"> </span><code>wp_options</code><span class="Apple-converted-space"> </span>with encryption using<span class="Apple-converted-space"> </span><code>wp_salt()</code></li><li>Use<span class="Apple-converted-space"> </span><code>wp_cron</code><span class="Apple-converted-space"> </span>for periodic data refreshes with staggered scheduling</li><li>Implement<span class="Apple-converted-space"> </span><code>wp_send_json_*</code><span class="Apple-converted-space"> </span>for AJAX responses</li><li>Use<span class="Apple-converted-space"> </span><code>wp_parse_args()</code><span class="Apple-converted-space"> </span>for configuration merging</li></ul><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><strong>Circuit Breaker States:</strong></p><pre style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><code>CLOSED (Normal) → [Failure Threshold] → OPEN (Blocking)
                                              ↓
                                    [Timeout Period]
                                              ↓
CLOSED ← [Success] ← HALF_OPEN (Testing)
</code></pre><h2 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">3. Quality Assurance Through Contract Testing</h2><h3 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">The Problem Space</h3><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">WordPress plugins often break due to:</p><ul style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><li>Unexpected data format changes from external sources</li><li>UI components receiving malformed data</li><li>Untested edge cases in production</li><li>No early warning system for degradation</li><li>Silent failures that corrupt data over time</li><li>Version mismatches between plugin and external service</li></ul><h3 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">Implementation Pattern: Runtime Contract Validation with Observability</h3><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><strong>Core Components:</strong></p><pre style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><code>ContractSystem (Validation Layer)
├── DataContracts (Schema Definitions)
├── RuntimeValidator (Live Checking)
├── ContractRecorder (Learning Mode)
├── SyntheticMonitor (Continuous Testing)
├── ObservabilityPipeline (Debugging)
└── VersionNegotiator (Compatibility)
</code></pre><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><strong>Actionable Implementation Steps:</strong></p><ul style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><li>Define contracts as PHP interfaces, JSON schemas, or OpenAPI specifications</li><li>Create decorator classes that wrap services with validation and timing</li><li>Implement "learning mode" that generates contracts from real data patterns</li><li>Add runtime validation that can be toggled via settings with performance modes</li><li>Build synthetic transactions testing critical paths on schedule</li><li>Create correlation IDs (UUIDs) that follow requests across components</li><li>Implement structured logging with contextual data capture and sampling</li><li>Add WordPress admin dashboard widgets showing system health metrics</li><li>Create WP-CLI commands for contract validation and generation</li><li>Build regression test suite from recorded production data</li><li>Implement canary releases with gradual rollout and automatic rollback</li><li>Add feature flags for disabling problematic code paths with UI controls</li><li>Create debug mode that captures full execution traces with filtering</li><li>Build admin tools for replaying failed operations with modification</li><li>Implement contract versioning with backward compatibility checks</li><li>Add performance budgets that alert on degradation</li><li>Create data quality scoring system for external responses</li></ul><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><strong>WordPress-Specific Considerations:</strong></p><ul style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><li>Use WordPress debug constants (<code>WP_DEBUG</code>,<span class="Apple-converted-space"> </span><code>WP_DEBUG_LOG</code>,<span class="Apple-converted-space"> </span><code>SCRIPT_DEBUG</code>)</li><li>Integrate with Query Monitor plugin for development</li><li>Leverage<span class="Apple-converted-space"> </span><code>doing_it_wrong()</code><span class="Apple-converted-space"> </span>for contract violations</li><li>Use WordPress hooks for observation points</li><li>Implement<span class="Apple-converted-space"> </span><code>wp_debug_backtrace_summary()</code><span class="Apple-converted-space"> </span>for lightweight stack traces</li><li>Use Action Scheduler for reliable synthetic monitoring</li></ul><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><strong>Contract Example:</strong></p><pre style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><code class="language-php">interface RepositoryDataContract {
    public function validate(array $data): ValidationResult;
    public function getRequiredFields(): array;
    public function getFieldTypes(): array;
    public function getVersion(): string;
    public function isBackwardCompatible(string $version): bool;
}
</code></pre><h2 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">4. WordPress-Specific Best Practices</h2><h3 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">Database and Caching Strategy</h3><ul style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><li>Use WordPress Transients API for temporary data with proper namespacing</li><li>Implement custom tables only when necessary with proper charset/collation</li><li>Leverage object cache when available with fallback detection</li><li>Add cache warming strategies for better UX with progress tracking</li><li>Implement cache invalidation strategies with tag-based clearing</li><li>Use<span class="Apple-converted-space"> </span><code>wp_cache_*</code><span class="Apple-converted-space"> </span>functions for memory caching within requests</li></ul><h3 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">Error Handling and Recovery</h3><ul style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><li>Use<span class="Apple-converted-space"> </span><code>WP_Error</code><span class="Apple-converted-space"> </span>consistently for error propagation with error codes</li><li>Implement admin notices for user-facing errors with dismissible options</li><li>Add recovery mechanisms via<span class="Apple-converted-space"> </span><code>wp_cron</code><span class="Apple-converted-space"> </span>with exponential backoff</li><li>Create rollback procedures for failed operations with audit trail</li><li>Implement dead letter queues for failed operations</li><li>Use<span class="Apple-converted-space"> </span><code>wp_die()</code><span class="Apple-converted-space"> </span>with custom handlers for graceful failures</li></ul><h3 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">Security Considerations</h3><ul style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><li>Validate capabilities before external requests using<span class="Apple-converted-space"> </span><code>current_user_can()</code></li><li>Sanitize all data from external sources with appropriate functions</li><li>Use nonces for state-changing operations with time-based expiration</li><li>Implement rate limiting per user with IP tracking</li><li>Add request signing for webhook endpoints</li><li>Store sensitive data encrypted with key rotation</li><li>Implement CSP headers for admin pages</li></ul><h3 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">Performance Optimization</h3><ul style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><li>Use<span class="Apple-converted-space"> </span><code>wp_defer_term_counting()</code><span class="Apple-converted-space"> </span>for bulk operations</li><li>Implement pagination for large datasets with cursor-based navigation</li><li>Add progress indicators for long operations with cancel capability</li><li>Use AJAX for non-blocking operations with request queuing</li><li>Implement lazy loading for heavy resources</li><li>Use<span class="Apple-converted-space"> </span><code>wp_suspend_cache_addition()</code><span class="Apple-converted-space"> </span>for bulk inserts</li><li>Add database query optimization with<span class="Apple-converted-space"> </span><code>EXPLAIN</code><span class="Apple-converted-space"> </span>analysis</li></ul><h3 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">Multisite Considerations</h3><ul style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><li>Use<span class="Apple-converted-space"> </span><code>switch_to_blog()</code><span class="Apple-converted-space"> </span>carefully with restore</li><li>Implement network-wide settings where appropriate</li><li>Consider per-site vs. network-wide data storage</li><li>Handle site creation/deletion hooks properly</li></ul><h2 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">5. Debugging and Maintenance Tools</h2><h3 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">Essential Debugging Infrastructure</h3><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><strong>Actionable Components:</strong></p><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><strong>Debug Panel</strong><span class="Apple-converted-space"> </span>(Admin Bar Integration)</p><ul style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><li>Real-time external API calls with timing and response size</li><li>State transitions with timestamps and triggers</li><li>Cache hit/miss ratios with memory usage</li><li>Failed operations with stack traces and context</li><li>Query performance with slow query highlighting</li><li>Memory usage timeline with peak detection</li><li>Hook execution order with timing</li></ul><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><strong>WP-CLI Commands</strong></p><pre style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><code class="language-bash">wp plugin-name state list               # Show all current states
wp plugin-name state transition &lt;id&gt;    # Manual state change
wp plugin-name cache clear [--type=]    # Selective cache clearing
wp plugin-name api test &lt;endpoint&gt;      # Test external endpoints
wp plugin-name contract validate        # Run contract tests
wp plugin-name debug capture --minutes=5 # Capture debug data
wp plugin-name replay &lt;operation-id&gt;    # Replay failed operation
</code></pre><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><strong>Admin Tools Interface</strong></p><ul style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><li>Visual state diagrams with transition history</li><li>API health dashboard with uptime percentages</li><li>Operation history browser with filtering</li><li>Manual retry interface with parameter editing</li><li>Debug log viewer with search and export</li><li>Performance profiler with flame graphs</li><li>Database query analyzer</li></ul><h3 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">Monitoring and Alerting</h3><ul style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><li>Log aggregation compatible format (JSON structured logging)</li><li>WordPress admin email alerts for critical failures with throttling</li><li>Metrics collection for external service reliability (Prometheus format)</li><li>Performance degradation detection with baseline comparison</li><li>Custom health check endpoint for monitoring services</li><li>Webhook notifications for critical events</li><li>Daily/weekly summary reports via email</li></ul><h3 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">Development Tools</h3><ul style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><li>Browser extension for state inspection</li><li>Postman/Insomnia collections for API testing</li><li>Docker environment with service mocking</li><li>Fixture generators from production data</li><li>Performance testing scripts</li></ul><h2 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">6. Testing Strategy</h2><h3 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">Test Pyramid for External Data Plugins</h3><pre style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><code>        E2E Tests
       /    5%    \
      Contract Tests
     /     15%      \
    Integration Tests
   /      30%        \
  Unit Tests (50%)
</code></pre><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><strong>1. Unit Tests</strong><span class="Apple-converted-space"> </span>(Fast, Isolated)</p><ul style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><li>Mock external dependencies with PHPUnit</li><li>Test state transitions with all edge cases</li><li>Validate data transformations with fixtures</li><li>Test error handling paths</li><li>Verify caching logic</li></ul><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><strong>2. Integration Tests</strong><span class="Apple-converted-space"> </span>(With WordPress)</p><ul style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><li>Test with WordPress loaded using WP_UnitTestCase</li><li>Verify hook integrations with proper priorities</li><li>Check database operations with transactions</li><li>Test multisite compatibility</li><li>Verify user capability checks</li></ul><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><strong>3. Contract Tests</strong><span class="Apple-converted-space"> </span>(External Boundaries)</p><ul style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><li>Validate API response formats with recordings</li><li>Test error scenarios with forced failures</li><li>Verify rate limit handling with time manipulation</li><li>Test timeout scenarios</li><li>Validate webhook payloads</li></ul><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><strong>4. End-to-End Tests</strong><span class="Apple-converted-space"> </span>(Full Flow)</p><ul style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><li>Test complete user workflows with Cypress/Playwright</li><li>Verify UI state management with visual regression</li><li>Check error recovery with failure injection</li><li>Test performance under load</li><li>Validate accessibility standards</li></ul><h3 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">Testing Tools and Utilities</h3><ul style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><li><strong>WP Mock</strong><span class="Apple-converted-space"> </span>for unit testing without WordPress</li><li><strong>Brain Monkey</strong><span class="Apple-converted-space"> </span>for testing WordPress hooks</li><li><strong>Faker</strong><span class="Apple-converted-space"> </span>for generating test data</li><li><strong>VCR</strong><span class="Apple-converted-space"> </span>for recording/replaying HTTP interactions</li><li><strong>PHPStan</strong><span class="Apple-converted-space"> </span>for static analysis</li><li><strong>PHPCS</strong><span class="Apple-converted-space"> </span>with WordPress coding standards</li></ul><h2 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">7. Implementation Priority Matrix</h2>
Priority | Component | Impact | Effort | ROI
-- | -- | -- | -- | --
CRITICAL | Circuit Breaker | Prevents cascade failures | Low | Very High
CRITICAL | Basic State Machine | Prevents data corruption | Medium | High
HIGH | Request Timeout Handler | Prevents freezing | Low | Very High
HIGH | Error Recovery | Improves reliability | Medium | High
HIGH | Contract Validation | Early error detection | Medium | High
MEDIUM | Repository Pattern | Code maintainability | High | Medium
MEDIUM | Event Sourcing | Debugging capability | Medium | Medium
MEDIUM | Comprehensive Caching | Performance improvement | Medium | High
LOW | Synthetic Monitoring | Proactive detection | High | Low
LOW | Visual Debug Tools | Developer experience | High | Low

<h2 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">9. Migration Strategy for Existing Plugins</h2><h3 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">Phase 1: Stabilization (Week 1-2)</h3><ol style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><li>Add timeout handling to all external calls</li><li>Implement basic error logging</li><li>Add circuit breaker to most critical path</li><li>Create fallback for primary data source</li></ol><h3 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">Phase 2: Observability (Week 3-4)</h3><ol style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><li>Add structured logging</li><li>Implement correlation IDs</li><li>Create debug panel</li><li>Add basic health checks</li></ol><h3 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">Phase 3: Resilience (Week 5-8)</h3><ol style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><li>Implement state machine for critical flows</li><li>Add comprehensive caching</li><li>Create retry mechanisms</li><li>Build contract validation</li></ol><h3 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">Phase 4: Excellence (Week 9-12)</h3><ol style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><li>Add synthetic monitoring</li><li>Implement event sourcing</li><li>Create visual debugging tools</li><li>Build comprehensive test suite</li></ol><h2 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">10. Code Examples and Templates</h2><h3 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">Basic Circuit Breaker Implementation</h3><pre style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><code class="language-php">class CircuitBreaker {
    private string $service;
    private int $threshold = 5;
    private int $timeout = 60;
    private array $failures = [];
    
    public function call(callable $operation) {
        $state = get_transient("circuit_{$this-&gt;service}_state");
        
        if ($state === 'open') {
            if ($this-&gt;shouldAttemptReset()) {
                $state = 'half-open';
            } else {
                throw new CircuitOpenException();
            }
        }
        
        try {
            $result = $operation();
            if ($state === 'half-open') {
                $this-&gt;reset();
            }
            return $result;
        } catch (Exception $e) {
            $this-&gt;recordFailure();
            if ($this-&gt;shouldOpen()) {
                $this-&gt;open();
            }
            throw $e;
        }
    }
}
</code></pre><h3 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">State Machine with WordPress Integration</h3><pre style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><code class="language-php">class WordPressStateMachine {
    private string $entity_id;
    private DataState $current_state;
    
    public function transition(DataState $new_state, array $context = []): void {
        if (!$this-&gt;current_state-&gt;canTransitionTo($new_state)) {
            throw new InvalidStateTransition();
        }
        
        $event = [
            'entity_id' =&gt; $this-&gt;entity_id,
            'from_state' =&gt; $this-&gt;current_state-&gt;value,
            'to_state' =&gt; $new_state-&gt;value,
            'context' =&gt; $context,
            'timestamp' =&gt; current_time('mysql'),
            'user_id' =&gt; get_current_user_id(),
        ];
        
        // Store event
        $this-&gt;storeEvent($event);
        
        // Update state
        $this-&gt;current_state = $new_state;
        set_transient("state_{$this-&gt;entity_id}", $new_state-&gt;value, HOUR_IN_SECONDS);
        
        // Trigger hooks
        do_action("state_transition_{$this-&gt;entity_id}", $new_state, $event);
        do_action("state_entered_{$new_state-&gt;value}", $this-&gt;entity_id, $context);
    }
}
</code></pre><h2 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">Conclusion</h2><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">This architecture provides resilience, observability, and maintainability for WordPress plugins that depend on external data. The patterns are modular - implement based on your plugin's complexity and critical failure points. Start with Circuit Breaker and Timeout Handling for immediate stability (can be done in hours), then layer in State Management and Contract Testing as the plugin matures. Remember:<span class="Apple-converted-space"> </span><strong>the goal is graceful degradation, not perfect availability</strong>.</p><h3 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">Quick Wins Checklist (Implement Today)</h3><ul style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><li>[ ] Add 5-second timeout to all external requests</li><li>[ ] Implement basic circuit breaker for primary API</li><li>[ ] Add error logging with context</li><li>[ ] Create fallback to cached data</li><li>[ ] Add loading states to UI</li><li>[ ] Implement request deduplication</li><li>[ ] Add retry with exponential backoff</li></ul><h3 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">Resources and Further Reading</h3><ul style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><li><a href="https://developer.wordpress.org/plugins/">WordPress Plugin Handbook</a></li><li><a href="https://microservices.io/patterns/reliability/circuit-breaker.html">Microservices.io - Circuit Breaker</a></li><li><a href="https://martinfowler.com/eaaDev/EventSourcing.html">Martin Fowler - Event Sourcing</a></li><li><a href="https://12factor.net/logs">12 Factor App - Logs</a></li></ul># Architectural Guide for WordPress Plugins with External Data Dependencies

## Overview
This guide provides battle-tested architectural patterns for WordPress plugins that integrate with third-party APIs, web scraping, or external data sources. These patterns emerged from real-world production issues including API rate limits, timeout failures, and UI state inconsistencies.

## Quick Start Decision Tree
```
Is your plugin...
├── Reading data only? → Start with Section 2 (Repository Pattern)
├── Managing complex states? → Start with Section 1 (State Machine)
├── Mission-critical? → Start with Section 3 (Contract Testing)
└── Already broken? → Start with Section 5 (Debugging Tools)
```

## 1. State Management Architecture

### The Problem Space
WordPress plugins managing external data face unique challenges:
- Multiple asynchronous operations with interdependent states
- UI components that must reflect accurate data status
- Recovery from partial failures without data corruption
- Debugging production issues without reproducible steps
- Race conditions between AJAX calls and state updates

### Implementation Pattern: Event-Sourced State Machine

**Core Components:**

```
StateManager (Orchestrator)
├── StateMachine (Rules Engine)
├── EventStore (Audit Log)
├── StateSnapshot (Recovery Points)
└── TransitionValidator (Data Integrity)
```

**Actionable Implementation Steps:**

- Define explicit state enums for each entity type (e.g., PENDING, FETCHING, PROCESSING, READY, ERROR, RETRY)
- Create a state transition matrix defining legal transitions with guards
- Log every state change as an immutable event with context (user, timestamp, trigger, previous state)
- Implement state snapshots at configurable intervals (every N transitions or time period)
- Add transition hooks for side effects (cache clearing, UI updates, notification sending)
- Build replay capability from event history for debugging
- Create WP-CLI commands for state inspection and manual transitions
- Store state in WordPress transients with proper expiration and fallback to database
- Implement state reconciliation on plugin activation/upgrade
- Add optimistic locking to prevent concurrent state modifications
- Create state visualization tools for admin dashboard

**WordPress-Specific Considerations:**
- Use `wp_schedule_single_event()` for delayed state transitions
- Leverage `shutdown` hook for state persistence
- Integrate with WordPress admin notices for state error reporting
- Use `wp_doing_ajax()` to handle AJAX-specific state logic
- Implement `wp_die()` handlers for graceful state failure

**Example State Definition:**
```php
enum DataState: string {
    case IDLE = 'idle';
    case FETCHING = 'fetching';
    case PROCESSING = 'processing';
    case READY = 'ready';
    case ERROR = 'error';
    case RETRY_PENDING = 'retry_pending';
    
    public function canTransitionTo(self $newState): bool {
        return match($this) {
            self::IDLE => in_array($newState, [self::FETCHING]),
            self::FETCHING => in_array($newState, [self::PROCESSING, self::ERROR, self::RETRY_PENDING]),
            self::PROCESSING => in_array($newState, [self::READY, self::ERROR]),
            self::ERROR => in_array($newState, [self::RETRY_PENDING, self::IDLE]),
            self::RETRY_PENDING => in_array($newState, [self::FETCHING, self::IDLE]),
            self::READY => in_array($newState, [self::IDLE, self::FETCHING]),
        };
    }
}
```

## 2. External Data Integration Layer

### The Problem Space
Direct API calls from WordPress plugins create:
- Cascading failures affecting user experience
- Difficult debugging of third-party issues
- No fallback when external services fail
- Inconsistent error handling across the codebase
- Memory exhaustion from large responses
- Blocking operations that freeze the admin interface

### Implementation Pattern: Repository Pattern with Circuit Breaker

**Core Components:**

```
DataRepository (Interface)
├── PrimarySource (API/Scraping)
├── FallbackSource (Cache/Alternative)
├── CircuitBreaker (Failure Protection)
├── RateLimiter (Compliance)
├── ResponseValidator (Data Quality)
└── StreamProcessor (Memory Management)
```

**Actionable Implementation Steps:**

- Create abstract `ExternalDataSource` interface with standard methods (fetch, validate, transform)
- Implement multiple data source adapters (API, GraphQL, REST, Scraping, RSS, WebSocket)
- Add circuit breaker that tracks failure rates per source with configurable thresholds
- Implement automatic fallback chain with configurable priorities and health scores
- Create rate limiting with token bucket or sliding window algorithms
- Add response validation against JSON schemas or contracts with detailed error reporting
- Implement multi-tier caching (memory → transient → database → file)
- Build mock data sources for development and testing with realistic delays
- Add health checks that probe each data source with lightweight requests
- Create admin UI for monitoring source health and manual source switching
- Log all external requests with timing, response codes, and payload sizes
- Implement webhook receivers for push-based updates with signature validation
- Add streaming support for large datasets to prevent memory issues
- Implement request deduplication to prevent redundant API calls
- Create request queuing system for batch processing

**WordPress-Specific Considerations:**
- Use `wp_remote_request()` with proper timeout and SSL verification
- Leverage `pre_http_request` filter for request mocking and modification
- Store credentials in `wp_options` with encryption using `wp_salt()`
- Use `wp_cron` for periodic data refreshes with staggered scheduling
- Implement `wp_send_json_*` for AJAX responses
- Use `wp_parse_args()` for configuration merging

**Circuit Breaker States:**
```
CLOSED (Normal) → [Failure Threshold] → OPEN (Blocking)
                                              ↓
                                    [Timeout Period]
                                              ↓
CLOSED ← [Success] ← HALF_OPEN (Testing)
```

## 3. Quality Assurance Through Contract Testing

### The Problem Space
WordPress plugins often break due to:
- Unexpected data format changes from external sources
- UI components receiving malformed data
- Untested edge cases in production
- No early warning system for degradation
- Silent failures that corrupt data over time
- Version mismatches between plugin and external service

### Implementation Pattern: Runtime Contract Validation with Observability

**Core Components:**

```
ContractSystem (Validation Layer)
├── DataContracts (Schema Definitions)
├── RuntimeValidator (Live Checking)
├── ContractRecorder (Learning Mode)
├── SyntheticMonitor (Continuous Testing)
├── ObservabilityPipeline (Debugging)
└── VersionNegotiator (Compatibility)
```

**Actionable Implementation Steps:**

- Define contracts as PHP interfaces, JSON schemas, or OpenAPI specifications
- Create decorator classes that wrap services with validation and timing
- Implement "learning mode" that generates contracts from real data patterns
- Add runtime validation that can be toggled via settings with performance modes
- Build synthetic transactions testing critical paths on schedule
- Create correlation IDs (UUIDs) that follow requests across components
- Implement structured logging with contextual data capture and sampling
- Add WordPress admin dashboard widgets showing system health metrics
- Create WP-CLI commands for contract validation and generation
- Build regression test suite from recorded production data
- Implement canary releases with gradual rollout and automatic rollback
- Add feature flags for disabling problematic code paths with UI controls
- Create debug mode that captures full execution traces with filtering
- Build admin tools for replaying failed operations with modification
- Implement contract versioning with backward compatibility checks
- Add performance budgets that alert on degradation
- Create data quality scoring system for external responses

**WordPress-Specific Considerations:**
- Use WordPress debug constants (`WP_DEBUG`, `WP_DEBUG_LOG`, `SCRIPT_DEBUG`)
- Integrate with Query Monitor plugin for development
- Leverage `doing_it_wrong()` for contract violations
- Use WordPress hooks for observation points
- Implement `wp_debug_backtrace_summary()` for lightweight stack traces
- Use Action Scheduler for reliable synthetic monitoring

**Contract Example:**
```php
interface RepositoryDataContract {
    public function validate(array $data): ValidationResult;
    public function getRequiredFields(): array;
    public function getFieldTypes(): array;
    public function getVersion(): string;
    public function isBackwardCompatible(string $version): bool;
}
```

## 4. WordPress-Specific Best Practices

### Database and Caching Strategy
- Use WordPress Transients API for temporary data with proper namespacing
- Implement custom tables only when necessary with proper charset/collation
- Leverage object cache when available with fallback detection
- Add cache warming strategies for better UX with progress tracking
- Implement cache invalidation strategies with tag-based clearing
- Use `wp_cache_*` functions for memory caching within requests

### Error Handling and Recovery
- Use `WP_Error` consistently for error propagation with error codes
- Implement admin notices for user-facing errors with dismissible options
- Add recovery mechanisms via `wp_cron` with exponential backoff
- Create rollback procedures for failed operations with audit trail
- Implement dead letter queues for failed operations
- Use `wp_die()` with custom handlers for graceful failures

### Security Considerations
- Validate capabilities before external requests using `current_user_can()`
- Sanitize all data from external sources with appropriate functions
- Use nonces for state-changing operations with time-based expiration
- Implement rate limiting per user with IP tracking
- Add request signing for webhook endpoints
- Store sensitive data encrypted with key rotation
- Implement CSP headers for admin pages

### Performance Optimization
- Use `wp_defer_term_counting()` for bulk operations
- Implement pagination for large datasets with cursor-based navigation
- Add progress indicators for long operations with cancel capability
- Use AJAX for non-blocking operations with request queuing
- Implement lazy loading for heavy resources
- Use `wp_suspend_cache_addition()` for bulk inserts
- Add database query optimization with `EXPLAIN` analysis

### Multisite Considerations
- Use `switch_to_blog()` carefully with restore
- Implement network-wide settings where appropriate
- Consider per-site vs. network-wide data storage
- Handle site creation/deletion hooks properly

## 5. Debugging and Maintenance Tools

### Essential Debugging Infrastructure

**Actionable Components:**

**Debug Panel** (Admin Bar Integration)
- Real-time external API calls with timing and response size
- State transitions with timestamps and triggers
- Cache hit/miss ratios with memory usage
- Failed operations with stack traces and context
- Query performance with slow query highlighting
- Memory usage timeline with peak detection
- Hook execution order with timing

**WP-CLI Commands**
```bash
wp plugin-name state list               # Show all current states
wp plugin-name state transition <id>    # Manual state change
wp plugin-name cache clear [--type=]    # Selective cache clearing
wp plugin-name api test <endpoint>      # Test external endpoints
wp plugin-name contract validate        # Run contract tests
wp plugin-name debug capture --minutes=5 # Capture debug data
wp plugin-name replay <operation-id>    # Replay failed operation
```

**Admin Tools Interface**
- Visual state diagrams with transition history
- API health dashboard with uptime percentages
- Operation history browser with filtering
- Manual retry interface with parameter editing
- Debug log viewer with search and export
- Performance profiler with flame graphs
- Database query analyzer

### Monitoring and Alerting
- Log aggregation compatible format (JSON structured logging)
- WordPress admin email alerts for critical failures with throttling
- Metrics collection for external service reliability (Prometheus format)
- Performance degradation detection with baseline comparison
- Custom health check endpoint for monitoring services
- Webhook notifications for critical events
- Daily/weekly summary reports via email

### Development Tools
- Browser extension for state inspection
- Postman/Insomnia collections for API testing
- Docker environment with service mocking
- Fixture generators from production data
- Performance testing scripts

## 6. Testing Strategy

### Test Pyramid for External Data Plugins

```
        E2E Tests
       /    5%    \
      Contract Tests
     /     15%      \
    Integration Tests
   /      30%        \
  Unit Tests (50%)
```

**1. Unit Tests** (Fast, Isolated)
- Mock external dependencies with PHPUnit
- Test state transitions with all edge cases
- Validate data transformations with fixtures
- Test error handling paths
- Verify caching logic

**2. Integration Tests** (With WordPress)
- Test with WordPress loaded using WP_UnitTestCase
- Verify hook integrations with proper priorities
- Check database operations with transactions
- Test multisite compatibility
- Verify user capability checks

**3. Contract Tests** (External Boundaries)
- Validate API response formats with recordings
- Test error scenarios with forced failures
- Verify rate limit handling with time manipulation
- Test timeout scenarios
- Validate webhook payloads

**4. End-to-End Tests** (Full Flow)
- Test complete user workflows with Cypress/Playwright
- Verify UI state management with visual regression
- Check error recovery with failure injection
- Test performance under load
- Validate accessibility standards

### Testing Tools and Utilities
- **WP Mock** for unit testing without WordPress
- **Brain Monkey** for testing WordPress hooks
- **Faker** for generating test data
- **VCR** for recording/replaying HTTP interactions
- **PHPStan** for static analysis
- **PHPCS** with WordPress coding standards

## 7. Implementation Priority Matrix

| Priority | Component | Impact | Effort | ROI |
|----------|-----------|---------|---------|-----|
| **CRITICAL** | Circuit Breaker | Prevents cascade failures | Low | Very High |
| **CRITICAL** | Basic State Machine | Prevents data corruption | Medium | High |
| **HIGH** | Request Timeout Handler | Prevents freezing | Low | Very High |
| **HIGH** | Error Recovery | Improves reliability | Medium | High |
| **HIGH** | Contract Validation | Early error detection | Medium | High |
| **MEDIUM** | Repository Pattern | Code maintainability | High | Medium |
| **MEDIUM** | Event Sourcing | Debugging capability | Medium | Medium |
| **MEDIUM** | Comprehensive Caching | Performance improvement | Medium | High |
| **LOW** | Synthetic Monitoring | Proactive detection | High | Low |
| **LOW** | Visual Debug Tools | Developer experience | High | Low |

## 8. Common Pitfalls and Solutions

| Pitfall | Consequence | Solution |
|---------|-------------|----------|
| Direct API calls in render | Page timeouts | Use pre-fetched/cached data |
| Synchronous external requests | UI freezing | Implement AJAX with queuing |
| Missing timeout handling | Infinite waits | Set 5-second timeouts with fallback |
| No rate limit respect | API bans | Token bucket with visual indicator |
| Tight coupling to API structure | Brittle code | Adapter pattern with versioning |
| No degradation strategy | Complete failure | Graceful degradation with feature flags |
| Insufficient logging | Blind debugging | Structured logging at boundaries |
| No replay capability | Lost operations | Event sourcing with context |
| Storing state in globals | Race conditions | Use transients with locking |
| Not handling partial success | Data inconsistency | Implement saga pattern |

## 9. Migration Strategy for Existing Plugins

### Phase 1: Stabilization (Week 1-2)
1. Add timeout handling to all external calls
2. Implement basic error logging
3. Add circuit breaker to most critical path
4. Create fallback for primary data source

### Phase 2: Observability (Week 3-4)
1. Add structured logging
2. Implement correlation IDs
3. Create debug panel
4. Add basic health checks

### Phase 3: Resilience (Week 5-8)
1. Implement state machine for critical flows
2. Add comprehensive caching
3. Create retry mechanisms
4. Build contract validation

### Phase 4: Excellence (Week 9-12)
1. Add synthetic monitoring
2. Implement event sourcing
3. Create visual debugging tools
4. Build comprehensive test suite

## 10. Code Examples and Templates

### Basic Circuit Breaker Implementation
```php
class CircuitBreaker {
    private string $service;
    private int $threshold = 5;
    private int $timeout = 60;
    private array $failures = [];
    
    public function call(callable $operation) {
        $state = get_transient("circuit_{$this->service}_state");
        
        if ($state === 'open') {
            if ($this->shouldAttemptReset()) {
                $state = 'half-open';
            } else {
                throw new CircuitOpenException();
            }
        }
        
        try {
            $result = $operation();
            if ($state === 'half-open') {
                $this->reset();
            }
            return $result;
        } catch (Exception $e) {
            $this->recordFailure();
            if ($this->shouldOpen()) {
                $this->open();
            }
            throw $e;
        }
    }
}
```

### State Machine with WordPress Integration
```php
class WordPressStateMachine {
    private string $entity_id;
    private DataState $current_state;
    
    public function transition(DataState $new_state, array $context = []): void {
        if (!$this->current_state->canTransitionTo($new_state)) {
            throw new InvalidStateTransition();
        }
        
        $event = [
            'entity_id' => $this->entity_id,
            'from_state' => $this->current_state->value,
            'to_state' => $new_state->value,
            'context' => $context,
            'timestamp' => current_time('mysql'),
            'user_id' => get_current_user_id(),
        ];
        
        // Store event
        $this->storeEvent($event);
        
        // Update state
        $this->current_state = $new_state;
        set_transient("state_{$this->entity_id}", $new_state->value, HOUR_IN_SECONDS);
        
        // Trigger hooks
        do_action("state_transition_{$this->entity_id}", $new_state, $event);
        do_action("state_entered_{$new_state->value}", $this->entity_id, $context);
    }
}
```

## Conclusion

This architecture provides resilience, observability, and maintainability for WordPress plugins that depend on external data. The patterns are modular - implement based on your plugin's complexity and critical failure points. Start with Circuit Breaker and Timeout Handling for immediate stability (can be done in hours), then layer in State Management and Contract Testing as the plugin matures. Remember: **the goal is graceful degradation, not perfect availability**.

### Quick Wins Checklist (Implement Today)
- [ ] Add 5-second timeout to all external requests
- [ ] Implement basic circuit breaker for primary API
- [ ] Add error logging with context
- [ ] Create fallback to cached data
- [ ] Add loading states to UI
- [ ] Implement request deduplication
- [ ] Add retry with exponential backoff

### Resources and Further Reading
- [[WordPress Plugin Handbook](https://developer.wordpress.org/plugins/)](https://developer.wordpress.org/plugins/)
- [[Microservices.io - Circuit Breaker](https://microservices.io/patterns/reliability/circuit-breaker.html)](https://microservices.io/patterns/reliability/circuit-breaker.html)
- [[Martin Fowler - Event Sourcing](https://martinfowler.com/eaaDev/EventSourcing.html)](https://martinfowler.com/eaaDev/EventSourcing.html)
- [[12 Factor App - Logs](https://12factor.net/logs)](https://12factor.net/logs)
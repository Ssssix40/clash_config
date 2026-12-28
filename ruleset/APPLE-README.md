# Apple routing

Home: Apple Intelligence (specific endpoints, overseas selector), Apple media (direct by default, selectable), Apple base (direct by default). Desktop Mihomo: all three rule sets and existing Apple fallback route to one 苹果服务 selector (proxy by default, DIRECT available). Shared Apple endpoints cannot always be classified by service. Apple Intelligence routing does not override regional eligibility. Existing custom rules retain precedence. Source: https://support.apple.com/en-us/101555 .

Templates: sub-store/mihomo/for-mihomo.yaml (home), sub-store/mihomo/for-mihomo-desktop.yaml (desktop). sing-box templates use home policy. Test with actual client before deploying.

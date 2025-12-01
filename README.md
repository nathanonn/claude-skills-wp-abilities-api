# WordPress Abilities API Skill for Claude Code

A Claude Code plugin marketplace providing intelligent documentation and implementation support for the WordPress Abilities API.

## Overview

This marketplace contains a specialized skill that provides context-aware documentation retrieval for the WordPress Abilities API - a standardized framework for registering, discovering, and executing discrete units of functionality (abilities) in WordPress. The skill automatically activates when you mention WordPress Abilities API terms (like `wp_register_ability`, ability categories, REST API endpoints, etc.) and provides smart documentation fetching based on your query context.

## Installation

To add this marketplace to your Claude Code installation:

```bash
/plugin marketplace add nathanonn/claude-skills-wp-abilities-api
```

After adding the marketplace, the `wp-abilities-api` skill will be available for installation and will automatically activate when working with WordPress plugins that use the Abilities API.

## Available Plugins

### wp-abilities-api

**Type:** Project Skill (Managed)

**Description:** Intelligent documentation system for the WordPress Abilities API with automatic activation and context-aware documentation retrieval.

**Features:**

- Automatic activation when WordPress Abilities API terms are mentioned
- Context-aware documentation fetching:
  - Implementation guides for coding queries
  - API references for parameter lookups
  - Smart multi-page fetching for complex integrations
- Comprehensive coverage of PHP, JavaScript, and REST API
- Implementation patterns and best practices
- Troubleshooting guides and common issue fixes

**API Coverage:**

- **PHP API:** `wp_register_ability`, `wp_register_ability_category`, `wp_get_ability`, `wp_get_abilities`, ability execution, permission callbacks
- **JavaScript Client:** `@wordpress/abilities` package, `getAbilities`, `executeAbility`, client-side registration
- **REST API:** `/wp-abilities/v1/` endpoints, ability execution, categories
- **Hooks:** Action and filter hooks for extensibility

## Usage

Once installed, the skill automatically provides documentation when you:

- Mention WordPress Abilities API function names in your queries
- Request implementation examples for abilities
- Ask for API references and parameters
- Work on WordPress plugin development with abilities

Example queries that will activate the skill:

- "How do I register an ability with input validation?"
- "What parameters does wp_register_ability accept?"
- "How do I execute a PHP ability from JavaScript?"
- "Show me how to expose an ability via REST API"

## Prerequisites

- Claude Code CLI installed and configured
- Basic familiarity with WordPress plugin development
- Understanding of PHP and WordPress hooks (recommended)

## Repository Structure

```
.claude/
└── skills/
    └── wp-abilities-api/
        ├── SKILL.md              # Skill definition and metadata
        └── references/
            ├── INDEX.md          # Searchable keyword reference
            ├── README.md         # Overview and quick reference
            ├── overview/         # Introduction docs
            ├── getting-started/  # Installation and basic usage
            ├── php-api/          # PHP function documentation
            ├── javascript-client/# JS client documentation
            ├── rest-api/         # REST endpoint documentation
            └── hooks/            # Action and filter hooks
```

## Development

To test this marketplace locally:

```bash
/plugin marketplace add ./path/to/claude-skills-wp-abilities-api
```

## Support

For issues, questions, or contributions, please visit:

- Repository: https://github.com/nathanonn/claude-skills-wp-abilities-api
- Contact: hello@nathanonn.com

## License

MIT License - see LICENSE file for details

## About WordPress Abilities API

The WordPress Abilities API provides a standardized framework for registering, discovering, and executing discrete units of functionality (abilities) in WordPress. It includes built-in support for REST API exposure, JavaScript client integration, permissions, validation, and extensibility through hooks.

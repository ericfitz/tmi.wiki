# TMI Terraform Analyzer

Automated Terraform infrastructure analysis tool for threat modeling using Claude AI.

## Overview

The TMI Terraform Analysis Tool automates the analysis of Terraform infrastructure code associated with threat models in the TMI platform. It uses Claude Sonnet 4.5 to analyze infrastructure components, relationships, data flows, and security considerations, then generates comprehensive markdown reports stored as notes in TMI.

**Repository**: `/Users/efitz/Projects/tmi-tf`

This is a proof-of-concept tool that demonstrates how AI can enhance threat modeling by automatically analyzing Infrastructure as Code (IaC) and identifying security concerns.

## Features

- **OAuth Authentication** - Seamless integration with TMI server using Google Sign-In
- **Smart Repository Discovery** - Automatically identifies GitHub repositories with Terraform code from threat models
- **Sparse Cloning** - Efficiently clones only Terraform and documentation files (not entire repos)
- **AI-Powered Analysis** - Leverages Claude Sonnet 4.5 to analyze infrastructure security
- **Visual Diagrams** - Generates mermaid diagrams showing architecture and data flows
- **Comprehensive Reports** - Creates detailed markdown reports with security observations
- **TMI Integration**
    - Stores analysis results as notes in threat models for easy collaboration
    - Generates and stores a TMI data flow diagram for more precise modeling

## Prerequisites

- Python 3.10 or higher
- [UV](https://github.com/astral-sh/uv) package manager
- Git
- Access to a TMI server (https://api.tmi.dev)
- Anthropic API key (for Claude)
- Optional: GitHub personal access token (for higher API rate limits)

## Installation

### 1. Clone the Repository

```bash
cd ~/Projects
git clone <repository-url> tmi-tf
cd tmi-tf
```

### 2. Configure Environment Variables

Copy the example environment file:

```bash
cp .env.example .env
```

Edit `.env` and set your API keys:

```bash
ANTHROPIC_API_KEY=your_actual_anthropic_api_key_here
GITHUB_TOKEN=your_github_token_here  # Optional but recommended
```

### 3. Install Dependencies

```bash
uv sync
```

## Configuration

All configuration is managed through the `.env` file:

| Variable | Description | Default |
|----------|-------------|---------|
| `TMI_SERVER_URL` | TMI server URL | `https://api.tmi.dev` |
| `TMI_OAUTH_IDP` | OAuth identity provider | `google` |
| `ANTHROPIC_API_KEY` | Claude API key | *Required* |
| `GITHUB_TOKEN` | GitHub personal access token | *Optional* |
| `MAX_REPOS` | Maximum repositories to analyze | `3` |
| `CLONE_TIMEOUT` | Git clone timeout in seconds | `300` |
| `ANALYSIS_NOTE_NAME` | Name for the generated note | `Terraform Analysis Report` |

### Configuration Details

**TMI_SERVER_URL**: The URL of your TMI server instance. Use `https://api.tmi.dev` for the public instance.

**ANTHROPIC_API_KEY**: Get your API key from [Anthropic Console](https://console.anthropic.com/). Required for Claude AI analysis.

**GITHUB_TOKEN**: Optional but highly recommended. Without a token, you're limited to 60 GitHub API requests per hour. With a token, you get 5,000 requests per hour. Create a token at [GitHub Settings > Developer settings > Personal access tokens](https://github.com/settings/tokens).

**MAX_REPOS**: Limits the number of repositories analyzed to avoid excessive API costs and processing time. Start with 1-3 repositories.

## Usage

### Basic Commands

#### View Configuration

```bash
uv run tmi-tf config-info
```

Shows current configuration including API endpoints, limits, and environment settings.

#### Authenticate with TMI

```bash
uv run tmi-tf auth
```

Opens a browser window for Google OAuth authentication. The token is cached in `~/.tmi-tf/token.json`.

#### List Repositories

```bash
uv run tmi-tf list-repos <threat-model-id>
```

Lists all repositories associated with a threat model and identifies which ones contain Terraform code.

#### Analyze Terraform Repositories

```bash
uv run tmi-tf analyze <threat-model-id>
```

The main command - analyzes Terraform code and creates a comprehensive report in TMI.

### Analysis Options

```bash
uv run tmi-tf analyze <threat-model-id> [OPTIONS]
```

**Options:**

- `--max-repos INTEGER` - Override maximum number of repositories to analyze
- `--dry-run` - Analyze but don't create note (output to stdout)
- `--output PATH` - Save markdown report to file
- `--force-auth` - Force new authentication (ignore cached token)
- `--verbose` - Enable verbose logging

### Examples

#### Basic Analysis

Analyze a threat model and save results to TMI:

```bash
uv run tmi-tf analyze abc-123-def-456
```

#### Save to File

Analyze and save the report to a local file:

```bash
uv run tmi-tf analyze abc-123-def-456 --output report.md
```

#### Preview Without Saving

Dry run to preview analysis without creating a note in TMI:

```bash
uv run tmi-tf analyze abc-123-def-456 --dry-run
```

#### Limit Repositories

Analyze only the first repository with verbose logging:

```bash
uv run tmi-tf analyze abc-123-def-456 --max-repos 1 --verbose
```

#### Full Analysis Workflow

```bash
# 1. Authenticate
uv run tmi-tf auth

# 2. List repositories to see what will be analyzed
uv run tmi-tf list-repos abc-123-def-456

# 3. Run analysis with verbose output
uv run tmi-tf analyze abc-123-def-456 --verbose --output analysis-$(date +%Y%m%d).md
```

## How It Works

The analysis process follows these steps:

### 1. Authentication

Authenticates with TMI server using Google OAuth 2.0. Opens browser for user consent, then caches the JWT token locally.

### 2. Discovery

Fetches the specified threat model and its associated repository references from TMI.

### 3. Filtering

Identifies GitHub repositories and filters to the first `MAX_REPOS` repositories containing Terraform files.

### 4. Sparse Cloning

For each repository, performs a sparse clone to download only:
- `.tf` files (Terraform configurations)
- `.tfvars` files (Terraform variables)
- `.md` files (Documentation)

This significantly reduces clone time and storage requirements.

### 5. Analysis

Sends Terraform code to Claude Sonnet 4.5 with specialized prompts requesting:
- Infrastructure inventory (compute, storage, network, security)
- Component relationships and dependencies
- Data flow mapping
- Security observations and concerns
- Architecture diagrams (mermaid format)

### 6. Report Generation

Aggregates findings from all repositories into a comprehensive markdown report including:
- Executive summary
- Per-repository analysis
- Consolidated security findings
- Threat modeling recommendations

### 7. Storage

Creates or updates a note in the TMI threat model with the analysis report, making it accessible to all team members.

## Analysis Output

The generated markdown report includes:

### Executive Summary

Overview of analyzed repositories with key statistics:
- Number of repositories analyzed
- Total Terraform resources discovered
- High-level security concerns

### Per-Repository Analysis

For each repository:

**Infrastructure Inventory:**
- Compute resources (EC2, Lambda, ECS, etc.)
- Storage resources (S3, RDS, DynamoDB, etc.)
- Network resources (VPC, subnets, security groups, etc.)
- Security resources (IAM, KMS, secrets, etc.)

**Component Relationships:**
- Dependencies between infrastructure components
- Network connectivity patterns
- Data flow paths

**Data Flow Mapping:**
- How data moves through the infrastructure
- External and internal data sources
- Sensitive data handling

**Security Observations:**
- Identified security concerns
- Missing security controls
- Configuration weaknesses
- Best practice violations

**Architecture Summary:**
- High-level system design
- Key architectural decisions
- Integration points

**Mermaid Diagram:**
- Visual representation of infrastructure
- Component relationships
- Network topology

### Consolidated Findings

Cross-repository insights:
- Common security patterns
- Shared vulnerabilities
- Integration risks
- Threat modeling recommendations

## Project Structure

```
tmi-tf/
├── tmi_tf/
│   ├── __init__.py
│   ├── cli.py                  # CLI interface
│   ├── config.py               # Configuration management
│   ├── auth.py                 # OAuth authentication
│   ├── tmi_client_wrapper.py  # TMI API client
│   ├── github_client.py        # GitHub API integration
│   ├── repo_analyzer.py        # Repository cloning and extraction
│   ├── claude_analyzer.py      # Claude AI integration
│   └── markdown_generator.py   # Report generation
├── prompts/
│   ├── terraform_analysis_system.txt  # System prompt for Claude
│   └── terraform_analysis_user.txt    # User prompt template
├── .env                        # Environment configuration (not in git)
├── .env.example                # Example environment file
├── pyproject.toml              # Project dependencies
└── README.md
```

## Customization

### Modifying Analysis Prompts

Edit the prompt templates in the `prompts/` directory to customize what Claude analyzes:

**System Prompt** (`prompts/terraform_analysis_system.txt`):
- Defines Claude's role and expertise
- Sets analysis methodology
- Specifies output format requirements

**User Prompt** (`prompts/terraform_analysis_user.txt`):
- Template for per-repository analysis requests
- Defines specific questions to answer
- Structures the analysis output

Example customization:

```txt
# Add to terraform_analysis_user.txt to focus on compliance
Additionally, analyze the infrastructure for:
- GDPR compliance requirements
- PCI-DSS requirements if payment data is involved
- SOC 2 control mappings
```

### Adjusting Analysis Scope

Modify sparse checkout patterns in `repo_analyzer.py` to include/exclude file types:

```python
patterns = [
    "*.tf",           # Terraform files
    "*.tfvars",       # Terraform variables
    "*.md",           # Documentation
    "*.yaml",         # Add Kubernetes manifests
    "*.yml",          # Add CI/CD configs
    "Dockerfile*",    # Add Docker files
]
```

### Customizing Report Format

Edit `markdown_generator.py` to change the report structure or add custom sections:

```python
def generate_report(self, analyses, metadata):
    # Add custom sections
    report = "# Custom Analysis Report\n\n"
    report += self._executive_summary(analyses)
    report += self._custom_section(analyses)  # Your custom section
    report += self._security_findings(analyses)
    return report
```

## Troubleshooting

### Authentication Issues

**Problem**: OAuth flow fails or token is rejected

**Solution**: Clear cached token and re-authenticate:

```bash
uv run tmi-tf clear-auth
uv run tmi-tf auth
```

**Problem**: "Token expired" error

**Solution**: Tokens expire after a set period. Force re-authentication:

```bash
uv run tmi-tf analyze <tm-id> --force-auth
```

### Rate Limits

**GitHub API Rate Limits:**

- Unauthenticated: 60 requests/hour
- Authenticated: 5,000 requests/hour

**Solution**: Set `GITHUB_TOKEN` in `.env` with a personal access token.

**Claude API Rate Limits:**

- Varies by Anthropic account tier
- Tool implements exponential backoff retry logic

**Solution**: Check your Anthropic account limits. Upgrade if needed or reduce `MAX_REPOS`.

### Clone Timeouts

**Problem**: Large repositories timeout during clone

**Solution**: Increase timeout in `.env`:

```bash
CLONE_TIMEOUT=600  # 10 minutes
```

Or exclude problematic repositories from the threat model.

### Large Repositories

**Problem**: Analysis fails or is truncated for very large Terraform codebases

**Cause**: Claude has a ~200K token context window. Very large files may exceed this.

**Solutions:**
1. Reduce `MAX_REPOS` to analyze fewer repositories
2. Split large Terraform files into smaller modules
3. Use `--max-repos 1` to analyze one repository at a time

### Analysis Quality Issues

**Problem**: Analysis is too generic or misses important details

**Solution**: Customize prompts to be more specific:
- Edit `prompts/terraform_analysis_system.txt` to add domain expertise
- Edit `prompts/terraform_analysis_user.txt` to ask specific questions
- Add examples of good analysis to the prompts

### Memory Issues

**Problem**: Tool crashes with memory errors on large repositories

**Solution**:
1. Reduce `MAX_REPOS`
2. Use sparse cloning more aggressively (edit patterns in `repo_analyzer.py`)
3. Increase system memory or run on a larger machine

## Limitations & Considerations

### Technical Limitations

- **Proof of Concept** - This is a PoC tool, not production-ready
- **Token Limits** - Claude has ~200K token context window; very large files may be truncated
- **GitHub Only** - Currently only supports GitHub repositories (not GitLab, Bitbucket, etc.)
- **Public Repos** - Best suited for public repositories; private repos require GitHub authentication
- **Sequential Processing** - Repositories are analyzed sequentially (not parallelized)
- **No State Management** - No resume capability if analysis fails mid-way

### Security Considerations

- **API Keys** - Never commit `.env` file - it contains sensitive credentials
- **Token Cache** - OAuth tokens are cached in `~/.tmi-tf/token.json`
- **Temporary Files** - Cloned repositories are stored in temp directories and cleaned up automatically
- **Network Security** - All API calls use HTTPS
- **AI Limitations** - Claude's analysis should complement, not replace, human security review

### Cost Considerations

- **Anthropic API** - Each analysis incurs API costs based on tokens processed
- **GitHub API** - Free with authentication token (5,000 requests/hour)
- **Storage** - Sparse cloning minimizes storage, but multiple analyses accumulate temporary files

### Operational Considerations

- **Analysis Time** - Can take several minutes per repository depending on size
- **Network Dependency** - Requires stable internet connection for API calls
- **Authentication** - OAuth tokens expire and require periodic re-authentication

## Best Practices

### For Accurate Analysis

1. **Add Repository Context** - Include README files and architecture docs in repositories
2. **Use Terraform Modules** - Well-structured modules improve analysis quality
3. **Document Decisions** - Add comments in Terraform explaining security decisions
4. **Review Analysis** - Always manually review Claude's findings for accuracy

### For Efficient Analysis

1. **Start Small** - Begin with `MAX_REPOS=1` to test and refine prompts
2. **Use Dry Run** - Test with `--dry-run` before creating notes in TMI
3. **Save to Files** - Use `--output` to keep historical analysis records
4. **Limit Scope** - Only add relevant repositories to threat models

### For Security

1. **Protect API Keys** - Never commit `.env` file
2. **Use Read-Only Tokens** - GitHub token only needs repo read access
3. **Review Before Sharing** - Analysis reports may contain sensitive infrastructure details
4. **Regular Updates** - Re-run analysis when infrastructure changes

## Future Enhancements

Potential improvements for future versions:

- Support for other Git providers (GitLab, Bitbucket)
- Parallel repository processing
- Resume capability for long-running analyses
- Terraform state file analysis
- Integration with terraform security scanners (tfsec, checkov)
- Custom analysis rules and filters
- Incremental analysis (only changed files)
- Multi-cloud support (AWS, Azure, GCP specific analysis)
- Cost estimation integration
- Compliance framework mapping (PCI-DSS, HIPAA, SOC 2)

## Contributing

This is a proof-of-concept tool. Contributions welcome for:
- Additional cloud provider support
- Enhanced analysis prompts
- Performance improvements
- Additional output formats
- Integration with other security tools

## Related Resources

- [TMI API Clients](TMI-API-Clients) - API client libraries
- [API Integration](API-Integration) - Integration patterns
- [Extending TMI](Extending-TMI) - Extension development
- [Issue Tracker Integration](Issue-Tracker-Integration) - Other integrations

## Support

For issues and questions:

1. Check logs with `--verbose` flag
2. Review configuration with `config-info` command
3. Ensure all prerequisites are installed
4. Verify TMI server accessibility
5. Check Anthropic API key validity
6. See [Getting Help](Getting-Help) for support channels

---

**Version**: 0.1.0
**Status**: Proof of Concept
**License**: Apache License 2.0

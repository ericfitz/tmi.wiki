# MCP Integration

This page will document TMI's integration with the Model Context Protocol (MCP) when implemented.

## Coming Soon

The Model Context Protocol (MCP) integration is planned for a future release of TMI. This integration will enable AI assistants and LLM-powered tools to interact with TMI threat models through a standardized protocol. We will also consider whether TMI needs to support the ability to invoke MCP servers.

## Implementation Status

**Current Status**: Not yet implemented

**Planned Timeline**: TBD

**Tracking**:
- [GitHub Issue #69, TMI as an MCP server](https://github.com/ericfitz/tmi/issues/69)
- [GitHub Issue #70, TMI ability to use MCP servers](https://github.com/ericfitz/tmi/issues/70)

## Learn More About MCP

The Model Context Protocol is an open standard for connecting AI assistants to data sources and tools.

**Resources**:
- [MCP Specification](https://spec.modelcontextprotocol.io/)
- [MCP GitHub Repository](https://github.com/modelcontextprotocol)
- [MCP Documentation](https://modelcontextprotocol.io/docs)

## Get Involved

Interested in MCP integration for TMI?

1. **Share your use case**: Open a GitHub discussion describing how you would use MCP with TMI, or add your comments to the issues above 
2. **Contribute**: Help design and implement the MCP integration
3. **Stay informed**: Watch the TMI repository for updates

**GitHub Discussions**:
- [Feature Requests](https://github.com/ericfitz/tmi/discussions/categories/feature-requests)
- [Development](https://github.com/ericfitz/tmi/discussions/categories/development)

## Alternative Integrations

While MCP integration is pending, you can integrate AI tools with TMI using:

1. **REST API**: Use TMI's REST API to build custom AI integrations (example: [TMI-TF Terraform analyzer](https://github.com/ericfitz/tmi-tf))
   - See [[REST-API-Reference]] for API documentation
   - Use generated SDKs for your language

2. **Webhooks**: Receive real-time notifications for AI processing
   - See [[Webhook-Integration]] for setup
   - Process threat model changes with AI services

3. **Addons**: Build AI-powered addons using the addon system
   - See [[Addon-System]] for details
   - Invoke AI analysis on-demand

## Example: AI Integration via API

While waiting for MCP support, here's how you can integrate AI tools today:

```python
import requests
import openai

# Configuration
TMI_API = 'https://api.tmi.dev'
TMI_TOKEN = 'your-tmi-token'
OPENAI_KEY = 'your-openai-key'

def analyze_threat_model_with_ai(threat_model_id):
    """Use AI to analyze a threat model"""

    # Fetch threat model from TMI
    response = requests.get(
        f'{TMI_API}/api/v1/threat-models/{threat_model_id}',
        headers={'Authorization': f'Bearer {TMI_TOKEN}'}
    )
    threat_model = response.json()

    # Fetch associated threats
    response = requests.get(
        f'{TMI_API}/api/v1/threats',
        params={'threat_model_id': threat_model_id},
        headers={'Authorization': f'Bearer {TMI_TOKEN}'}
    )
    threats = response.json()

    # Format for AI analysis
    context = f"""
    Threat Model: {threat_model['name']}
    Description: {threat_model['description']}

    Identified Threats:
    {format_threats(threats)}

    Please analyze this threat model and suggest:
    1. Any missing threats
    2. Improvements to existing threats
    3. Prioritization recommendations
    """

    # Call OpenAI
    client = openai.OpenAI(api_key=OPENAI_KEY)
    response = client.chat.completions.create(
        model="gpt-4",
        messages=[
            {"role": "system", "content": "You are a security expert analyzing threat models."},
            {"role": "user", "content": context}
        ]
    )

    analysis = response.choices[0].message.content
    return analysis

def format_threats(threats):
    """Format threats for AI analysis"""
    return '\n'.join([
        f"- {t['title']} (Severity: {t['severity']}, Category: {t['category']})"
        for t in threats
    ])
```

This approach works today and provides AI-assisted threat modeling capabilities while we work on native MCP integration.

## Related Documentation

- [[REST-API-Reference]] - TMI REST API
- [[Webhook-Integration]] - Webhook system
- [[Addon-System]] - Addon system for extensions
- [[API-Integration]] - API integration guide
- [[Extending-TMI]] - Extending TMI capabilities

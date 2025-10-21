# terraform-plugin-sdk

## Project Overview
Firefly's fork of HashiCorp's Terraform Plugin SDK v2 - the Go framework for building Terraform providers. Enables Firefly to develop and maintain custom Terraform providers with specific modifications and enhancements tailored to the Firefly platform's needs.

## Architecture
- **Language**: Go
- **Upstream**: hashicorp/terraform-plugin-sdk
- **Purpose**: Foundation for custom Terraform provider development
- **Compatibility**: Terraform 0.12.0+

## Why Firefly Maintains This Fork

### 1. Custom Provider Development
Foundation for Firefly-specific Terraform providers:
- `terraform-provider-firefly` - Firefly platform resources
- `test-firefly-terraform-provider` - Testing and validation
- Custom resource type implementations

### 2. Controlled Updates
- Pin specific SDK versions for stability
- Test upstream changes before adoption
- Apply custom patches when needed
- Maintain compatibility with Firefly's provider ecosystem

### 3. Internal Modifications
- Custom logging integrations
- Modified validation logic
- Enhanced testing utilities
- Platform-specific behaviors

## Key Components

### Plugin Framework
Core SDK for provider development:
```go
import (
    "github.com/hashicorp/terraform-plugin-sdk/v2/helper/schema"
    "github.com/hashicorp/terraform-plugin-sdk/v2/plugin"
)

func main() {
    plugin.Serve(&plugin.ServeOpts{
        ProviderFunc: Provider,
    })
}
```

### Schema System
Define resources and data sources:
```go
func resourceFireflyAsset() *schema.Resource {
    return &schema.Resource{
        Create: resourceFireflyAssetCreate,
        Read:   resourceFireflyAssetRead,
        Update: resourceFireflyAssetUpdate,
        Delete: resourceFireflyAssetDelete,

        Schema: map[string]*schema.Schema{
            "name": {
                Type:     schema.TypeString,
                Required: true,
            },
            // Additional fields...
        },
    }
}
```

### Helper Libraries
- **schema**: Resource and data source definitions
- **validation**: Input validation utilities
- **resource**: CRUD operation helpers
- **acctest**: Acceptance testing framework

## Upstream Documentation

For comprehensive SDK documentation, refer to:
- [Official Documentation](https://www.terraform.io/plugin/sdkv2)
- [pkg.go.dev](https://pkg.go.dev/github.com/hashicorp/terraform-plugin-sdk/v2)
- [GitHub Repository](https://github.com/hashicorp/terraform-plugin-sdk)
- [Provider Development Guide](https://learn.hashicorp.com/collections/terraform/providers)

## Usage in Firefly Ecosystem

### Firefly Provider Development
```go
// Example: Firefly custom provider using this SDK
package main

import (
    "github.com/hashicorp/terraform-plugin-sdk/v2/helper/schema"
    "github.com/hashicorp/terraform-plugin-sdk/v2/plugin"
)

func Provider() *schema.Provider {
    return &schema.Provider{
        Schema: map[string]*schema.Schema{
            "api_key": {
                Type:        schema.TypeString,
                Required:    true,
                Sensitive:   true,
                DefaultFunc: schema.EnvDefaultFunc("FIREFLY_API_KEY", nil),
            },
        },

        ResourcesMap: map[string]*schema.Resource{
            "firefly_asset":        resourceFireflyAsset(),
            "firefly_integration":  resourceFireflyIntegration(),
            "firefly_policy":       resourceFireflyPolicy(),
        },

        DataSourcesMap: map[string]*schema.Resource{
            "firefly_account": dataSourceFireflyAccount(),
        },

        ConfigureContextFunc: providerConfigure,
    }
}
```

### Integration Points
- **Codify Engine**: Uses SDK patterns for code generation
- **Provider Registry**: Custom providers built on this SDK
- **Testing Framework**: Acceptance tests for provider validation

## Differences from Upstream

### Custom Patches
Check `git log` for Firefly-specific commits:
```bash
git log --grep="firefly" --grep="custom" --all
```

### Dependency Management
May use specific versions of dependencies for compatibility with Firefly's tech stack.

## Development

### Building
```bash
# Clone repository
git clone git@github.com:infralight/terraform-plugin-sdk.git
cd terraform-plugin-sdk

# Build
go build ./...

# Run tests
go test ./...
```

### Updating from Upstream
```bash
# Add upstream remote
git remote add upstream https://github.com/hashicorp/terraform-plugin-sdk.git

# Fetch upstream changes
git fetch upstream

# Merge upstream changes
git merge upstream/main

# Resolve conflicts and test
go test ./...
```

## Integration with Firefly Platform

### Custom Provider Development
This SDK enables Firefly to create providers for:
- Managing Firefly platform resources via Terraform
- Integrating with internal Firefly services
- Codifying cloud resources with custom logic

### Codify Engine
The codify engine uses patterns from this SDK to:
- Generate valid Terraform HCL
- Structure resource definitions
- Apply schema validation rules

### Provider Testing
Firefly's provider tests leverage SDK's acceptance testing framework:
```go
func TestAccFireflyAsset_basic(t *testing.T) {
    resource.Test(t, resource.TestCase{
        PreCheck:     func() { testAccPreCheck(t) },
        Providers:    testAccProviders,
        CheckDestroy: testAccCheckFireflyAssetDestroy,
        Steps: []resource.TestStep{
            {
                Config: testAccFireflyAssetConfig_basic,
                Check: resource.ComposeTestCheckFunc(
                    testAccCheckFireflyAssetExists("firefly_asset.test"),
                ),
            },
        },
    })
}
```

## Best Practices

### 1. Version Pinning
Lock SDK version in provider `go.mod`:
```go
require github.com/hashicorp/terraform-plugin-sdk/v2 v2.29.0
```

### 2. Schema Design
- Use computed fields for API-generated values
- Implement proper validation
- Document schema with descriptions
- Mark sensitive fields appropriately

### 3. Error Handling
```go
func resourceCreate(d *schema.ResourceData, meta interface{}) error {
    client := meta.(*Client)

    resource, err := client.Create(...)
    if err != nil {
        return fmt.Errorf("error creating resource: %w", err)
    }

    d.SetId(resource.ID)
    return resourceRead(d, meta)
}
```

### 4. Testing
- Write acceptance tests for all resources
- Test create, read, update, delete operations
- Test import functionality
- Validate schema changes

## Resources

- [Terraform Plugin SDK Documentation](https://www.terraform.io/plugin/sdkv2)
- [Provider Development Tutorials](https://learn.hashicorp.com/collections/terraform/providers)
- [SDK pkg.go.dev](https://pkg.go.dev/github.com/hashicorp/terraform-plugin-sdk/v2)
- [HashiCorp Provider Design Principles](https://www.terraform.io/plugin/best-practices)
- [SDK GitHub Repository](https://github.com/hashicorp/terraform-plugin-sdk)

## License

Proprietary - Firefly (fork of MPL-2.0 licensed HashiCorp project)

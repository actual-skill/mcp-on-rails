# MCP on Rails

Transform your Rails application into an MCP (Model Context Protocol) Node that can act as both server and client.

## Features

- **MCP Nodes**: Rails apps become MCP Nodes with server and client capabilities
- **Endpoints**: Define multiple MCP endpoints per node with different transports
- **Skills**: Modular collections of tools, resources, and prompts that can be attached to endpoints
- **Transports**: Support for STDIO, SSE, and HTTP transports
- **Rails Integration**: Generators, rake tasks, and Rails conventions

## Installation

Add to your Gemfile:

```ruby
gem 'mcp-on-rails'
```

Then run:

```bash
bundle install
rails generate mcp_on_rails:install
```

## Quick Start

### 1. Define a Skill

```ruby
# app/mcp/skills/greeting_skill.rb
class GreetingSkill < McpOnRails::Skill::Base
  skill_name :greeting
  description "Greeting tools"

  tool :hello do
    description "Say hello to someone"

    input_schema do
      property :name, type: "string", description: "Name to greet"
      required :name
    end

    handler do |args|
      "Hello, #{args[:name]}!"
    end
  end

  resource "app://greeting/{name}" do
    name "Greeting"
    description "Get a greeting for a specific name"
    mime_type "text/plain"

    handler do |params|
      "Welcome, #{params[:name]}!"
    end
  end
end
```

### 2. Configure the Node

```ruby
# app/mcp/mcp_node.rb
McpOnRails::Node.configure do |node|
  node.server_endpoint :main do |endpoint|
    endpoint.add_skill GreetingSkill
  end
end
```

### 3. Start the Server

```bash
bin/mcp_server
```

Or use the HTTP/SSE transport with your Rails server.

## Concepts

### MCP Node
An MCP Node is a Rails application configured with MCP capabilities. Each node can have multiple endpoints.

### Endpoints
Endpoints are connection points that can be either servers (accepting connections) or clients (initiating connections). Each endpoint has:
- A type (`:server` or `:client`)
- A transport (`:stdio`, `:sse`, or `:http`)
- One or more skills attached

### Skills
Skills are modular collections of related functionality:
- **Tools**: Actions that can be called with arguments
- **Resources**: Data that can be read by URI
- **Prompts**: Template prompts with arguments

## Generators

```bash
# Install MCP on Rails
rails generate mcp_on_rails:install

# Generate a new skill
rails generate mcp_on_rails:skill MySkill --tools=search,create --prompts=help

# Generate a new endpoint
rails generate mcp_on_rails:endpoint external --type=client --transport=http
```

## Rake Tasks

```bash
# Start the MCP server (STDIO)
rake mcp:server

# Show node information
rake mcp:info

# List all skills
rake mcp:skills

# List all tools
rake mcp:tools

# Test a tool
rake "mcp:call_tool[hello,{\"name\":\"World\"}]"
```

## Configuration

```ruby
# config/initializers/mcp_on_rails.rb
McpOnRails.configure do |config|
  config.node_name = "my-rails-app"
  config.node_version = "1.0.0"
  config.default_transport = :stdio
  config.server_enabled = true
  config.client_enabled = true
  config.skills_path = "app/mcp/skills"
  config.auto_discover_skills = true
end
```

## Using as a Client

Connect to external MCP servers:

```ruby
# Connect to an MCP server
connection = McpOnRails::Client.connect("https://example.com/mcp")

# List tools
tools = connection.list_tools

# Call a tool
result = connection.call_tool("search", { query: "rails" })

# Read a resource
content = connection.read_resource("file://readme.md")
```

## License

MIT

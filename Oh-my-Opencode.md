/home/maispace/.config/opencode/oh-my-openagent.json

{
  "$schema": "https://raw.githubusercontent.com/code-yeongyu/oh-my-openagent/dev/assets/oh-my-opencode.schema.json",
  "agents": {
    "sisyphus": {
      "model": "github-copilot/claude-opus-4.5",
      "variant": "max",
      "fallback_models": [
        {
          "model": "opencode/claude-opus-4-5",
          "variant": "max"
        }
      ]
    },
    "hephaestus": {
      "model": "github-copilot/gpt-5.4",
      "variant": "medium",
      "fallback_models": [
        {
          "model": "opencode/gpt-5.4",
          "variant": "medium"
        }
      ]
    },
    "oracle": {
      "model": "github-copilot/gpt-5.4",
      "variant": "high",
      "fallback_models": [
        {
          "model": "opencode/gpt-5.2",
          "variant": "high"
        }
      ]
    },
    "explore": {
      "model": "github-copilot/gpt-5.4-mini",
      "fallback_models": [
        {
          "model": "opencode/gpt-5.4-nano"
        }
      ]
    },
    "multimodal-looker": {
      "model": "github-copilot/gpt-5-mini",
      "variant": "medium",
      "fallback_models": [
        {
          "model": "opencode/gpt-5.4-nano"
        }
      ]
    },
    "prometheus": {
      "model": "github-copilot/claude-opus-4.5",
      "variant": "max",
      "fallback_models": [
        {
          "model": "opencode/claude-opus-4-5",
          "variant": "max"
        }
      ]
    },
    "metis": {
      "model": "github-copilot/claude-opus-4.5",
      "variant": "max",
      "fallback_models": [
        {
          "model": "opencode/claude-opus-4-5",
          "variant": "max"
        }
      ]
    },
    "momus": {
      "model": "github-copilot/gpt-5.4",
      "variant": "xhigh",
      "fallback_models": [
        {
          "model": "opencode/gpt-5.2",
          "variant": "xhigh"
        }
      ]
    },
    "atlas": {
      "model": "github-copilot/claude-sonnet-4.6",
      "fallback_models": [
        {
          "model": "opencode/claude-opus-4-5"
        }
      ]
    },
    "sisyphus-junior": {
      "model": "github-copilot/claude-sonnet-4.6",
      "fallback_models": [
        {
          "model": "opencode/claude-opus-4-5"
        }
      ]
    }
  },
  "categories": {
    "visual-engineering": {
      "model": "github-copilot/gemini-3.1-pro-preview",
      "variant": "high",
      "fallback_models": [
        {
          "model": "opencode/claude-opus-4-5",
          "variant": "max"
        }
      ]
    },
    "ultrabrain": {
      "model": "github-copilot/gemini-3.1-pro-preview",
      "variant": "high",
      "fallback_models": [
        {
          "model": "opencode/claude-opus-4-5",
          "variant": "max"
        }
      ]
    },
    "deep": {
      "model": "github-copilot/gpt-5.4",
      "variant": "medium",
      "fallback_models": [
        {
          "model": "opencode/gpt-5.2",
          "variant": "high"
        }
      ]
    },
    "artistry": {
      "model": "github-copilot/gemini-3.1-pro-preview",
      "variant": "high",
      "fallback_models": [
        {
          "model": "opencode/claude-opus-4-5",
          "variant": "max"
        }
      ]
    },
    "quick": {
      "model": "github-copilot/gpt-5.4-mini",
      "fallback_models": [
        {
          "model": "opencode/gpt-5.4-nano"
        }
      ]
    },
    "unspecified-low": {
      "model": "github-copilot/claude-sonnet-4.6",
      "fallback_models": [
        {
          "model": "opencode/gpt-5.4"
        }
      ]
    },
    "unspecified-high": {
      "model": "github-copilot/claude-sonnet-4.6",
      "fallback_models": [
        {
          "model": "opencode/gpt-5.4"
        }
      ]
    },
    "writing": {
      "model": "github-copilot/gemini-3-flash-preview",
      "fallback_models": [
        {
          "model": "opencode/gpt-5.4"
        }
      ]
    }
  }
}
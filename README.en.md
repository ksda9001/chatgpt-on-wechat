# ChatGPT on WeChat

[简体中文](README.md)

A Python bot framework connecting language models to messaging channels such as personal WeChat, WeChat Official Accounts, and WeCom. This repository preserves a historical version of the upstream [zhayujie/chatgpt-on-wechat](https://github.com/zhayujie/chatgpt-on-wechat), on the feat-1.3.5 branch. It is not an official ChatGPT or WeChat client.

> This is historical documentation. Model names, prices, account requirements, messaging integrations, and deployment offers in the 2023 source docs may no longer apply. Use legitimate accounts and APIs, obtain consent from conversation participants, and keep keys and chat content out of the repository. No model, messaging, or deployment service was accessed for this documentation update.

## First call: try terminal mode rather than connecting WeChat

To check this historical framework's chat behavior, use an invented question rather than a real conversation. The root app.py provides a terminal mode (--cmd), so there is no need to connect a WeChat channel first.

1. Set up the isolated Python environment and dependencies below, copy config-template.json into a local config.json, supply your own authorized API credentials, and verify compatibility between the current provider/model and old client.
2. Select the terminal channel (channel_type = terminal), or explicitly request it in your local run:

```sh
python app.py --cmd
```

3. At the User: prompt, submit a non-personal test sentence such as “Explain a Pomodoro timer in one sentence.” If the old client is compatible, usage is available, and the request succeeds, expect a Bot: reply. The model request may incur charges.
4. Only try other channels in explicitly authorized test conversations; real WeChat/WeCom connectivity was not tested. On startup or model failure, first check configuration, dependency versions and service compatibility. Do not repeatedly sign in or use unknown credentials.

## Features in the historical release

- Private/group text conversations with configurable triggers and multi-turn context.
- Personal WeChat, Official Accounts, and WeCom channel integrations.
- Optional speech recognition and synthesis providers, and image-generation integrations.
- Extensible plugins, including role switching, filtering, and conversation tools.
- Optional tool hub integration: [chatgpt-tool-hub](https://github.com/goldfishh/chatgpt-tool-hub).

Demonstration: [original demo video](https://user-images.githubusercontent.com/26161723/233777277-e3b9928e-b88f-43e2-b0e0-3cbc923bc799.mp4), credited to [Visionn](https://www.wangpc.cc/).

## Repository layout

| Path | Purpose |
| --- | --- |
| [app.py](app.py) | Application entry point |
| [config.py](config.py), [config-template.json](config-template.json) | Configuration and template |
| [channel](channel), [bridge](bridge), [bot](bot) | Messaging channels, dispatch and model integration |
| [plugins](plugins) | Plugin system and examples |
| [voice](voice), [translate](translate) | Voice and language-related integrations |
| [requirements.txt](requirements.txt), [requirements-optional.txt](requirements-optional.txt) | Base and optional dependencies |
| [docker](docker), [Dockerfile](Dockerfile), [nixpacks.toml](nixpacks.toml) | Historical deployment artifacts |

## Local development

The upstream documentation for this version recommended Python 3.8 (roughly 3.7.1–3.9.x), with platform-specific compatibility caveats. Use an isolated development environment and review dependencies/security before installing an older release.

```sh
git clone https://github.com/ksda9001/chatgpt-on-wechat.git
cd chatgpt-on-wechat
python -m venv .venv
```

Activate the environment and install the checked-in requirements:

```sh
pip install -r requirements.txt
```

Optional integrations use requirements-optional.txt; some speech providers require additional tools such as FFmpeg and their own authorized service accounts. Review [config-template.json](config-template.json) and [config.py](config.py), create a local untracked config.json, and supply only your own permitted credentials. The historical application entry is `python app.py`; it was not run during this review.

## Configuration reference

| Area | Relevant historical options |
| --- | --- |
| Model | Model selection and provider parameters; verify present provider compatibility |
| Private chat | single_chat_prefix and single_chat_reply_prefix |
| Group scope | group_chat_prefix, group_name_white_list, group_chat_in_one_session |
| Speech/image | speech_recognition, group_speech_recognition, voice_reply_voice, image_create_prefix |
| Context and capacity | conversation_max_tokens, clear_memory_commands, rate_limit_chatgpt, rate_limit_dalle |
| Optional behavior | character_desc, hot_reload, subscription messages |

Prefer narrow, consented chat scopes and explicit bot identification. Avoid processing entire contact lists, private sessions, or group conversations without participants' consent. Configuration, credentials, saved session state, and conversations may be sensitive.

## Integrations and deployment

- See the original [WeCom guide](channel/wechatcom/README.md), [Official Accounts guide](channel/wechatmp/README.md), [plugin guide](plugins/README.md) and [terminal integration example](https://github.com/zhayujie/chatgpt-on-wechat/blob/master/channel/terminal/terminal_channel.py).
- Historical deployment paths cover local operation, server processes, Docker Compose, and Railway. See the [original Chinese deployment instructions](README.md#运行), the checked-in [docker](docker) directory, and [Dockerfile](Dockerfile). Verify present platform terms, prices, and account eligibility rather than relying on old free-tier claims.
- The original change log credits LinkAI integration and contributed channels/plugins, including [LinkAI](https://chat.link-ai.tech/console), [@lanvent](https://github.com/lanvent), [@JS00000](https://github.com/JS00000), [@goldfishh](https://github.com/goldfishh), and [wanggang1987](https://github.com/wanggang1987). Full historical credits, troubleshooting, configuration details, and community material remain in the [Chinese README](README.md).

## License

[MIT License](LICENSE), original copyright (c) 2022 zhayujie. Upstream: [zhayujie/chatgpt-on-wechat](https://github.com/zhayujie/chatgpt-on-wechat).

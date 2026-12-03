---
layout: default
title: Projects
permalink: /projects/
---

<header class="page-header">
    <h1 class="page-title">Projects</h1>
    <p class="page-subtitle">Open-source infrastructure, MCP bridges, and real-time graphics experiments.</p>
</header>

<section class="project-block">
    <div class="project-block-head">
        <h2 class="project-block-title">Everything as MCPs</h2>
        <span class="project-category">Agent Tooling &middot; MCP Suite</span>
    </div>
    <p class="project-lead">
        A collection of remote <a href="https://modelcontextprotocol.io/" target="_blank" rel="noopener noreferrer">Model Context Protocol (MCP)</a>
        servers and outbound-only HTTPS relays that turn research writing environments and local/intranet coding agents
        into secure, interoperable tools for hosted AI clients.
    </p>

    <div class="subproject-grid">
        <article class="subproject-card">
            <h3 class="subproject-name">
                <a href="https://github.com/Maxmilite/overleaf-mcp" target="_blank" rel="noopener noreferrer">overleaf-mcp</a>
            </h3>
            <p class="subproject-desc">
                Remote Streamable HTTP + OAuth 2.1 MCP server for Overleaf over its Git bridge, enabling hosted clients
                to read, parse LaTeX section trees, and edit manuscripts safely.
            </p>
            <div class="subproject-footer">
                <span class="tech-tag">Node.js &middot; OAuth 2.1</span>
                <a href="https://github.com/Maxmilite/overleaf-mcp" class="link-pill" target="_blank" rel="noopener noreferrer">GitHub</a>
            </div>
        </article>

        <article class="subproject-card">
            <h3 class="subproject-name">
                <a href="https://github.com/Maxmilite/pi-agent-for-mcp" target="_blank" rel="noopener noreferrer">pi-agent-for-mcp</a>
            </h3>
            <p class="subproject-desc">
                Puts a local <code>pi</code> coding agent behind an outbound-only HTTPS MCP relay so cloud models can inspect
                and edit your local workspace only while explicitly connected via <code>/connect</code>.
            </p>
            <div class="subproject-footer">
                <span class="tech-tag">Node.js &middot; Relay</span>
                <a href="https://github.com/Maxmilite/pi-agent-for-mcp" class="link-pill" target="_blank" rel="noopener noreferrer">GitHub</a>
            </div>
        </article>

        <article class="subproject-card">
            <h3 class="subproject-name">
                <a href="https://github.com/Maxmilite/codex-as-mcp" target="_blank" rel="noopener noreferrer">codex-as-mcp</a>
            </h3>
            <p class="subproject-desc">
                Zero-dependency Node.js bridge exposing a remote/intranet OpenAI Codex CLI (<code>codex app-server</code>)
                over HTTPS MCP with <code>tmux</code> interactivity, approval gates, and mid-turn steering.
            </p>
            <div class="subproject-footer">
                <span class="tech-tag">Node.js &middot; Codex CLI</span>
                <a href="https://github.com/Maxmilite/codex-as-mcp" class="link-pill" target="_blank" rel="noopener noreferrer">GitHub</a>
            </div>
        </article>
    </div>
</section>

<section class="project-block">
    <div class="project-block-head">
        <h2 class="project-block-title">
            <a href="https://github.com/Maxmilite/derivative-shaders-for-macos" target="_blank" rel="noopener noreferrer">Derivative Shaders for macOS</a>
        </h2>
        <span class="project-category">Real-Time Graphics</span>
    </div>

    <div class="project-split">
        <div class="project-preview">
            <img src="{{ '/assets/projects/derivative-macos.jpg' | relative_url }}" alt="Derivative Shaders rendered on macOS Apple Silicon">
        </div>
        <div>
            <p class="project-lead" style="margin-bottom: 1rem;">
                An unofficial macOS / Apple Silicon port of the <em>Derivative</em> Iris shaderpack for Minecraft.
                Rewritten from desktop OpenGL 4.5+ (compute shaders and SSBOs) to run inside macOS Metal's
                OpenGL 4.1 ceiling while preserving the full pipeline: Bruneton precomputed atmosphere,
                raymarched volumetric clouds &amp; fog, water reflections and caustics, SSR, SSAO, soft coloured shadows,
                and HDR post-processing.
            </p>
            <div class="tech-tags">
                <span class="tech-tag">GLSL</span>
                <span class="tech-tag">OpenGL 4.1</span>
                <span class="tech-tag">Apple Silicon / Metal</span>
                <span class="tech-tag">Iris Shaders</span>
            </div>
            <div class="pub-links">
                <a href="https://github.com/Maxmilite/derivative-shaders-for-macos" class="link-pill" target="_blank" rel="noopener noreferrer">GitHub</a>
            </div>
        </div>
    </div>
</section>

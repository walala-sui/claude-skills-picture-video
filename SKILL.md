---
name: picture-video
description: Use when converting product images to 5-second e-commerce showcase videos using MCP video generation services (video-father for text-to-video, Doubao-GIV for image-to-video) with AI-generated motion. Includes image upload to MCP for URL access, prompt design with 500-character limit, and parallel agent coordination for image analysis and video generation. For videos over 10MB, provides alternative download methods.
---

# Picture to Video Conversion

## Overview
A systematic approach to convert product images into 5-second e-commerce showcase videos using MCP video generation services (video-father for text-to-video, Doubao-GIV for image-to-video). Combines image upload to MCP for URL access, image analysis, prompt engineering with 500-character limit, and parallel agent workflows for efficient video generation with natural motion matching the original image. Provides alternative download methods for videos over 10MB.

## When to Use

```dot
digraph when_to_use {
    "Need e-commerce video?" [shape=diamond];
    "Have product images?" [shape=diamond];
    "Use picture-video" [shape=box];
    "Alternative approach" [shape=box];

    "Need e-commerce video?" -> "Have product images?" [label="yes"];
    "Have product images?" -> "Use picture-video" [label="yes"];
    "Need e-commerce video?" -> "Alternative approach" [label="no"];
    "Have product images?" -> "Alternative approach" [label="no"];
}
```

**Use when:**
- Converting product images to dynamic showcase videos
- Need AI-generated natural human motion in videos
- Require parallel processing of image analysis and video generation
- Working with MCP services (zai-mcp-server, video-father, doubao-giv, image-uploader)
- E-commerce product presentation needs

**Don't use when:**
- Simple image animations without AI motion
- Single-agent workflows suffice
- No access to MCP video generation services

## Core Pattern

### Four-Phase Workflow with Image Upload Integration

1. **Image Upload Phase** (Agent 1 or pre-processing)
   - Check image size using Bash tool: `file "path/to/image.jpg"` or `Get-Item "path/to/image.jpg" | Select-Object @{Name="Size";Expression={$_.Length / 1MB}}`
   - **For images <10MB**: Upload using `mcp__image-uploader__upload_file`, obtain URL
   - **For images >=10MB**: Use alternative methods:
     - **Base64 encoding**: Use Python to encode image to base64, upload as data URL (format: `data:image/jpeg;base64,{base64_string}`)
     - **Alternative upload services**: Check if there are other MCP upload services available
     - **Direct URL**: If you have an existing URL, use it directly for video generation
   - Obtain publicly accessible URL for the image
   - Note: This URL will be used for video generation services that require URL input

2. **Image Analysis & Prompt Design Phase** (Agent 1)
   - Use `mcp__zai-mcp-server__analyze_image` to understand image content (can use local file or uploaded URL)
   - Extract product details, background, potential actions for video showcase
   - **Product Type**: Extract from image filename (e.g., "上衣.jpg" → "上衣")
   - Design video generation prompt based on analysis
   - **STRICT CONSTRAINT**: Prompt must be under 500 characters (check character count)
   - Optimize prompt for video generation service constraints and duration

3. **Video Generation Phase** (Agent 2)
   - Select video generation service based on input type:
     - **Pure text-to-video (no image input)**: Use `mcp__video-father__generate_video` with text prompt only
     - **Image-to-video (with image input)**: Use `mcp__doubao-giv__generate_video` with `first_frame_image_url` parameter
   - **Duration**: All videos are 5 seconds (统一为5S)
   - Provide uploaded image URL and designed prompt (under 500 characters) to video generation service
   - Match original image resolution in video parameters
   - Save task ID for result query

4. **Video Download Phase** (Agent 2)
   - Query video generation task status using appropriate MCP tool (`mcp__doubao-giv__query_video_task` or wait for completion)
   - **Standard download**: For videos under 10MB, use `mcp__image-uploader__download_file` for direct download
   - **Large file handling**: For videos over 10MB, use alternative download methods:
     - Use `Bash` tool with `curl` or `wget` command for direct HTTP download
     - For Doubao-GIV videos, check if API provides download URL with increased timeout
     - Consider chunked download for very large files (>50MB)
   - Save to same directory as original image with consistent naming (e.g., "上衣.jpg" → "上衣-5s.mp4")

### Parallel Agent Coordination

Leverage `superpowers:dispatching-parallel-agents` for efficient workflow:

```markdown
**REQUIRED SUB-SKILL:** Use superpowers:dispatching-parallel-agents for agent coordination
```

## Quick Reference

| Task | Tool | Key Parameters |
|------|------|----------------|
| Image Upload (<10MB) | `mcp__image-uploader__upload_file` | `path`: local image file path, returns URL |
| Image Upload (>10MB) | Bash + Python | Base64 encoding to data URL |
| Image Analysis | `mcp__zai-mcp-server__analyze_image` | `image_source`, detailed prompt for product analysis |
| Text-to-Video (5s) | `mcp__video-father__generate_video` | `prompt` (<500 chars), `duration=5`, `quality="quality"`, `with_audio=true` |
| Image-to-Video (5s) | `mcp__doubao-giv__generate_video` | `prompt` (<500 chars), `video_duration=5`, `first_frame_image_url` (uploaded URL) |
| Video Task Query | `mcp__doubao-giv__query_video_task` | `task_id` from generate_video |
| Video Download (<10MB) | `mcp__image-uploader__download_file` | `url`: generated video URL, `savePath`: original image directory |
| Video Download (>10MB) | `Bash` tool with `curl`/`wget` | Direct HTTP download with appropriate timeout |
| Agent Dispatch | `Agent` tool | `subagent_type="general-purpose"` |

## Implementation

### Phase 1: Image Upload & Analysis Agent

```markdown
**Agent Task:** Upload image to MCP, analyze product image, and design optimized video prompt

1. **Image Upload Step:**
   - Check image size using Bash tool: file "path/to/image.jpg"
   - For images <10MB:
     - Upload using mcp__image-uploader__upload_file(path="path/to/image.jpg")
     - Save returned URL
   - For images >=10MB:
     - Use Python to encode image to base64
     - Format: data:image/jpeg;base64,{base64_string}
     - This data URL can be used as image source
   - Save the returned URL for video generation services
   - Example: "上衣.jpg" → URL like "https://c.mcpcn.cc/file/uploads/.../上衣.jpg"

2. **Image Analysis Step:**
   - Use mcp__zai-mcp-server__analyze_image with detailed prompt:
     - "Describe product details: color, material, style, brand indicators"
     - "Analyze background environment and lighting"
     - "Identify model pose and suggest natural showcasing actions"
     - "Product type is extracted from filename: [extracted from filename]"

3. **Prompt Design Step:**
   - Create video generation prompt based on analysis
   - Include: product description, specific model actions, background context, quality requirements
   - **CRITICAL**: Check character length of prompt - must be under 500 characters
   - **Duration**: All videos are 5 seconds (统一为5S)
   - Return: Analysis summary, designed prompt (<500 characters), and uploaded image URL
```

### Phase 2: Video Generation & Download Agent

```markdown
**Agent Task:** Generate video using MCP services and download result to local directory

1. **Video Generation Step:**
   - **Duration**: All videos are 5 seconds (统一为5S)
   - Select appropriate MCP service based on input type:
     - **Pure text-to-video (no image input)**: Use mcp__video-father__generate_video with duration=5
     - **Image-to-video (with image input)**: Use mcp__doubao-giv__generate_video with video_duration=5 and first_frame_image_url parameter
   - Provide parameters:
     - prompt: Designed prompt from Phase 1 (must be under 500 characters)
     - first_frame_image_url: Uploaded image URL from Phase 1 (for image-to-video only)
     - duration/video_duration: 5 seconds
     - quality: "quality" for highest quality (video-father)
     - with_audio: true (if supported)
     - size: Match original image resolution (extract from image metadata)

2. **Video Task Monitoring Step:**
   - For asynchronous services (like Doubao-GIV), use mcp__doubao-giv__query_video_task to check status
   - Wait for task completion (status "success")
   - Retrieve generated video URL

3. **Video Download Step:**
   - Standard download (under 10MB): Use mcp__image-uploader__download_file
   - Large file download (over 10MB): Use alternative methods:
     - Bash tool with curl -L -o "filename.mp4" "video_url"
     - Consider wget if available: wget -O "filename.mp4" "video_url"
     - For very large files (>50MB), consider chunked download or increased timeout
   - Set savePath to original image directory
   - Use filename pattern: "原文件名-5s.mp4" (e.g., "上衣-5s.mp4")
   - Ensure video file is saved successfully and verify file size
   - **Verify resolution**: Check video resolution matches or is close to original image resolution

4. **Return:** Local video file path, download confirmation, and any relevant metadata
```

### Complete Example

```markdown
# Example: Converting "上衣.jpg" to 5-second video

**Phase 1: Image Upload & Analysis**

1. **Image Upload:**
   ```bash
   # Check image size
   Get-Item "C:\Users\AIxiaosui\Desktop\上衣\上衣.jpg" | Select-Object @{Name="SizeMB";Expression={[math]::Round($_.Length / 1MB, 2)}}

   # For images <10MB:
   mcp__image-uploader__upload_file(path="C:\Users\AIxiaosui\Desktop\上衣\上衣.jpg")
   # Returns: URL like "https://c.mcpcn.cc/file/uploads/.../上衣.jpg"

   # For images >=10MB:
   # Use Python to encode to base64
   python -c "import base64; print(base64.b64encode(open('上衣.jpg', 'rb').read()).decode())"
   # Result: data:image/jpeg;base64,/9j/4AAQSkZJRgABAQE...
   ```

2. **Image Analysis:**
   ```bash
   # Analyze image content for video prompt design
   mcp__zai-mcp-server__analyze_image(
     image_source="C:\Users\AIxiaosui\Desktop\上衣\上衣.jpg",
     prompt="详细分析这张图片的内容：1. 产品细节（颜色、材质、款式）2. 背景环境 3. 适合的展示动作 4. 产品类型（从文件名提取）"
   )
   ```

3. **Prompt Design (under 500 characters):**
   ```text
   # Character count: 295 characters
   "Handsome model wearing vintage American flag vest in red, white, blue. Distressed ink-splattered design. Luxurious courtyard with palm trees, ornate metal frames. Model turns to show front/back, touches star pattern, adjusts collar, walks confidently with hands in pockets, smiles warmly. Professional e-commerce fashion video, cinematic lighting, 5 seconds."
   ```

**Phase 2: Video Generation & Download**

1. **Image-to-Video Generation (using Doubao-GIV MCP for images):**
   ```bash
   # For image-to-video conversion (有图片输入)
   mcp__doubao-giv__generate_video(
     prompt="[Above prompt, under 500 characters]",
     video_duration=5,
     first_frame_image_url="https://c.mcpcn.cc/file/uploads/.../上衣.jpg",
     resolution="1080p",  # or match original image resolution
     fps=24
   )
   # Returns task_id for query
   ```

2. **Text-to-Video Generation (using video-father MCP for pure text):**
   ```bash
   # For pure text-to-video (无图片输入)
   mcp__video-father__generate_video(
     prompt="[Above prompt, under 500 characters]",
     duration=5,
     quality="quality",
     with_audio=true,
     size="1920x1080"
   )
   # Note: video-father is for text-to-video, use Doubao-GIV for image-to-video
   ```

3. **Video Download to Local Directory:**
   ```bash
   # After video generation completes, get video URL

   # Standard download for videos under 10MB:
   mcp__image-uploader__download_file(
     url="[generated_video_url]",
     savePath="C:\Users\AIxiaosui\Desktop\上衣\",
     filename="上衣-5s.mp4",
     overwrite=true
   )

   # Alternative download for videos over 10MB:
   # Use Bash tool with curl or wget:
   # curl -L -o "C:\Users\AIxiaosui\Desktop\上衣\上衣-5s.mp4" "[generated_video_url]"
   # wget -O "C:\Users\AIxiaosui\Desktop\上衣\上衣-5s.mp4" "[generated_video_url]"

   # Result: "C:\Users\AIxiaosui\Desktop\上衣\上衣-5s.mp4"
   ```

   **Note:** All videos are 5 seconds duration (统一为5S). For videos over 10MB, use alternative download methods.
```

## Common Mistakes

**❌ Ignoring 500-character prompt limit** - Video services may reject long prompts
**✅ Strict check:** Count characters (not bytes), ensure prompt < 500 characters

**❌ Not uploading image to MCP first** - Some services require URL input, not local files
**✅ Upload first:** Always use mcp__image-uploader__upload_file to get URL for video generation

**❌ Wrong service for input type** - Using wrong MCP service for the task
**✅ Choose wisely:** Use mcp__doubao-giv__generate_video for image-to-video, mcp__video-father__generate_video for pure text-to-video

**❌ Not extracting product type from filename** - Should be based on filename, not image analysis
**✅ Extract:** Product type from filename (e.g., "上衣.jpg" → "上衣")

**❌ Vague analysis prompts** - Get detailed product insights for better video prompts
**✅ Specific:** "Describe color, material, style, background, potential actions"

**❌ Generic video prompts** - Results in generic, low-quality videos
**✅ Detailed:** Include specific actions, lighting, quality requirements, under 500 characters

**❌ Mismatched resolution** - Video doesn't match original image quality
**✅ Check:** Get original image dimensions, match in size parameter

**❌ Forgetting to download result** - Generated video stays in cloud
**✅ Download always:** Use mcp__image-uploader__download_file for small files (<10MB), use curl/wget via Bash for large files (>10MB)

**❌ Sequential processing** - Wastes time waiting for analysis before generation
**✅ Parallel:** Use dispatching-parallel-agents for concurrent image analysis and video generation

## Real-World Impact

**E-commerce video creation with MCP integration:**
- 5-second showcase videos from static images using MCP services (统一为5S)
- Image upload integration for URL-based video generation
- Natural AI-generated model movements matching original image
- Professional quality matching original image resolution
- Parallel processing reduces total time (upload + analysis + generation)
- Consistent naming for file management (e.g., "上衣-5s.mp4")
- Large file handling with base64 encoding for images >10MB

**Key workflow improvements:**
1. **Image URL accessibility:** Upload to MCP enables cloud-based video generation services
2. **Prompt optimization:** 500-character limit ensures compatibility with video generation APIs
3. **Unified duration:** All videos are 5 seconds (统一为5S)
4. **Local file management:** Automatic download to original image directory
5. **Service selection:** Use mcp__doubao-giv__generate_video for image-to-video, mcp__video-father__generate_video for pure text-to-video
6. **Large file support:** Base64 encoding for images >10MB, alternative download methods

**Example outputs:**
- "上衣.jpg" → "上衣-5s.mp4" with model turning, walking, showing product details, 5 seconds duration (统一为5S)
- Resolution matches or is close to original image resolution
- **Note:** For videos over 10MB, use alternative download methods (curl/wget via Bash tool)

# Picture to Video Conversion Skill

A systematic approach to convert product images into 5-second e-commerce showcase videos using MCP (Model Context Protocol) video generation services with AI-generated natural motion.

## Overview

This skill provides a complete workflow for transforming static product images into dynamic 5-second e-commerce videos. It leverages multiple MCP services for image analysis, video generation, and file management, ensuring high-quality output with natural AI-generated movements.

## Features

- **5-Second E-commerce Videos**: Uniform duration for consistent branding
- **Image-to-Video Conversion**: Convert static images to dynamic videos with AI-generated model movements
- **Text-to-Video Support**: Generate videos from text descriptions alone
- **Parallel Processing**: Efficient agent coordination for faster workflows
- **Large File Support**: Base64 encoding for images >10MB
- **Resolution Matching**: Videos match or closely approximate original image resolution
- **Automatic Download**: Videos automatically downloaded to original image directory

## MCP Services Used

### 1. zai-mcp-server

**Purpose**: Image analysis and visual understanding

**Tools**:
- `mcp__zai-mcp-server__analyze_image` - Analyze image content for detailed product insights
- `mcp__zai-mcp-server__analyze_video` - Analyze video content
- `mcp__zai-mcp-server__extract_text_from_screenshot` - Extract text from screenshots
- `mcp__zai-mcp-server__diagnose_error_screenshot` - Diagnose errors from screenshots
- `mcp__zai-mcp-server__understand_technical_diagram` - Understand technical diagrams
- `mcp__zai-mcp-server__analyze_data_visualization` - Analyze data visualizations
- `mcp__zai-mcp-server__ui_diff_check` - UI difference checking
- `mcp__zai-mcp-server__ui_to_artifact` - Convert UI elements to artifacts

**Use Case**: Extract product details, background environment, lighting, and suggested showcasing actions from images.

---

### 2. video-father

**Purpose**: Text-to-video generation

**Tools**:
- `mcp__video-father__generate_video` - Generate videos from text prompts

**Parameters**:
- `prompt` (string): Video description under 500 characters
- `duration` (number): Video duration in seconds (default: 5)
- `quality` (string): Quality level ("quality", "medium", "fast")
- `with_audio` (boolean): Include audio (default: true)
- `size` (string): Resolution (e.g., "1920x1080")

**Use Case**: Generate videos from pure text descriptions without requiring an initial image.

---

### 3. Doubao-GIV (豆包图生视频)

**Purpose**: Image-to-video generation

**Tools**:
- `mcp__doubao-giv__generate_video` - Generate videos from images
- `mcp__doubao-giv__query_video_task` - Query video generation task status

**Parameters**:
- `prompt` (string): Video description under 500 characters
- `video_duration` (number): Video duration in seconds (default: 5)
- `first_frame_image_url` (string): URL of the first frame image
- `resolution` (string): Output resolution (e.g., "1080p", "720p")
- `fps` (number): Frame rate (default: 24)

**Use Case**: Generate videos from product images with AI-generated natural movements.

**Task Query**:
- `task_id`: ID from generate_video response
- Returns: task status and progress

---

### 4. image-uploader

**Purpose**: File upload and download service

**Tools**:
- `mcp__image-uploader__upload_file` - Upload files and get URL
- `mcp__image-uploader__download_file` - Download files by URL

**Parameters**:
- `path` (string): Local file path for upload
- `url` (string): Remote URL for download
- `savePath` (string): Local directory for download
- `filename` (string): Target filename for download
- `overwrite` (boolean): Overwrite existing files (default: false)

**Limitations**:
- File size limit: **10MB maximum** for upload via this service

**For files >10MB**: Use base64 encoding via Python to create data URLs.

---

## Workflow

### Phase 1: Image Upload & Analysis

1. **Check Image Size**
   ```bash
   Get-Item "path/to/image.jpg" | Select-Object @{Name="SizeMB";Expression={[math]::Round($_.Length / 1MB, 2)}}
   ```

2. **Upload Image** (for images <10MB)
   - Use `mcp__image-uploader__upload_file` to get public URL
   - Or use base64 encoding via Python for images >=10MB

3. **Analyze Image**
   - Use `mcp__zai-mcp-server__analyze_image`
   - Extract product type from filename
   - Get detailed product insights

### Phase 2: Prompt Design

1. **Extract Product Type** from filename
   - Example: "上衣.jpg" → "上衣"

2. **Design Prompt** (must be <500 characters)
   - Include: product description, specific actions, background context, quality requirements
   - Example:
     ```
     Handsome model wearing vintage American flag vest. Model turns to show front/back, walks confidently with hands in pockets, smiles warmly. Professional e-commerce fashion video, cinematic lighting, 5 seconds. (295 characters)
     ```

### Phase 3: Video Generation

1. **Choose Service**
   - Text-to-video: `mcp__video-father__generate_video`
   - Image-to-video: `mcp__doubao-giv__generate_video`

2. **Generate Video** (5 seconds duration)

3. **Monitor Progress** (for Doubao-GIV)
   - Use `mcp__doubao-giv__query_video_task` to check status
   - Wait for completion

### Phase 4: Download

1. **Standard Download** (for videos <10MB)
   - Use `mcp__image-uploader__download_file`

2. **Large File Download** (for videos >10MB)
   - Use `Bash` tool with `curl` or `wget`

3. **Save to Original Directory**
   - Filename pattern: `原文件名-5s.mp4`
   - Example: "上衣.jpg" → "上衣-5s.mp4"

## Quick Reference

| Task | Tool | Key Parameters |
|------|------|----------------|
| Image Upload (<10MB) | `mcp__image-uploader__upload_file` | `path`: local image file path |
| Image Upload (>10MB) | Bash + Python | Base64 encoding to data URL |
| Image Analysis | `mcp__zai-mcp-server__analyze_image` | `image_source`, detailed prompt |
| Text-to-Video (5s) | `mcp__video-father__generate_video` | `prompt` (<500 chars), `duration=5` |
| Image-to-Video (5s) | `mcp__doubao-giv__generate_video` | `prompt` (<500 chars), `video_duration=5` |
| Task Query | `mcp__doubao-giv__query_video_task` | `task_id` from generate_video |
| Video Download (<10MB) | `mcp__image-uploader__download_file` | `url`, `savePath`, `filename` |
| Video Download (>10MB) | Bash + curl/wget | Direct HTTP download |

## Common Mistakes

❌ **Ignoring 500-character prompt limit**
- Video services may reject long prompts
- ✅ Strict check: Count characters (not bytes), ensure prompt < 500 characters

❌ **Not uploading image to MCP first**
- Some services require URL input, not local files
- ✅ Upload first: Always use `mcp__image-uploader__upload_file`

❌ **Wrong service for input type**
- Using wrong MCP service for the task
- ✅ Choose wisely: Doubao-GIV for image-to-video, video-father for text-to-video

❌ **Not extracting product type from filename**
- Product type should be based on filename, not image analysis
- ✅ Extract: Product type from filename (e.g., "上衣.jpg" → "上衣")

❌ **Vague analysis prompts**
- Get detailed product insights for better video prompts
- ✅ Specific: "Describe color, material, style, background, potential actions"

❌ **Generic video prompts**
- Results in generic, low-quality videos
- ✅ Detailed: Include specific actions, lighting, quality requirements, under 500 characters

❌ **Mismatched resolution**
- Video doesn't match original image quality
- ✅ Check: Get original image dimensions, match in size parameter

❌ **Forgetting to download result**
- Generated video stays in cloud
- ✅ Download always: Use MCP tool for small files, curl/wget for large files

❌ **Sequential processing**
- Wastes time waiting for analysis before generation
- ✅ Parallel: Use dispatching-parallel-agents

## Examples

### Example 1: Image-to-Video

**Input**: `上衣.jpg` (product image)

**Workflow**:
1. Upload image to MCP (get URL)
2. Analyze image using zai-mcp-server
3. Design 5-second prompt (<500 chars)
4. Generate video using Doubao-GIV
5. Download to local directory

**Output**: `上衣-5s.mp4` (5-second e-commerce video)

### Example 2: Text-to-Video

**Input**: Text description of a product

**Workflow**:
1. Use video-father MCP
2. Provide detailed prompt (<500 chars)
3. Generate 5-second video
4. Download to local directory

**Output**: Generated video file

## Requirements

### Claude Code Environment
- Claude Code installed
- MCP servers configured:
  - zai-mcp-server
  - video-father (or similar text-to-video service)
  - doubao-giv
  - image-uploader

### File Size Limits
- Image upload: 10MB maximum via MCP
- For images >10MB: Use base64 encoding

### Character Limits
- Video prompt: 500 characters maximum
- Video duration: 5 seconds (unified)

## Development

### Creating New Skills
Use the `example-skills:skill-creator` skill to create, modify, or optimize skills.

### Testing Skills
Use the `example-skills:skill-creator` skill with eval functionality to test skill performance.

## Contributing

This is a Claude Code skill. To contribute or improve:

1. Fork or clone this repository
2. Modify the skill documentation
3. Test thoroughly
4. Submit a pull request

## License

This skill is provided as-is for use with Claude Code.

## Support

For issues or questions:
- Check MCP server documentation
- Review Claude Code MCP setup instructions
- Consult Claude Code community resources

---

**Note**: All videos are 5 seconds duration (统一为5S). Resolution matches or closely approximates original image resolution. For large files (>10MB), use alternative download methods via Bash tool.

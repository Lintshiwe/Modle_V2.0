# Models

Repository name: `Modle_V2.0`

Hugging Face model repo: pending deployment

Place Ultralytics YOLO segmentation `.pt` weights here.

Examples:

- `yolo11n-seg.pt` for a small pretrained segmentation baseline.
- `warehouse-yolo-seg.pt` for custom trained warehouse classes.

The app does not include trained warehouse weights. COCO-pretrained weights may not detect pallets, damaged packages, shelves, PPE, or other warehouse-specific classes until you fine-tune with your own dataset.

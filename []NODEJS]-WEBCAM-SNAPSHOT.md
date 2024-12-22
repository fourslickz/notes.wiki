```
const express = require('express');
const Webcam = require('node-webcam');
const fs = require('fs');
const path = require('path');

const app = express();
const port = 3000;

// Webcam configuration
const webcamOptions = {
    width: 640,
    height: 480,
    quality: 100,
    saveShots: true, // Save the snapshot
    output: 'png',  // Image format
    device: false,  // Auto detect the webcam
    callbackReturn: 'buffer',  // Return image as a buffer
};

// Initialize the webcam
const webcam = Webcam.create(webcamOptions);

// Route to capture a snapshot
app.get('/snapshot', (req, res) => {
    webcam.capture('snapshot', function (err, data) {
        if (err) {
            return res.status(500).send('Error capturing snapshot');
        }

        // Save image as a file
        const imagePath = path.join(__dirname, 'snapshot.png');
        fs.writeFile(imagePath, data, (err) => {
            if (err) {
                return res.status(500).send('Error saving image');
            }
            res.sendFile(imagePath);
        });
    });
});

// Serve static files (optional)
app.use(express.static(path.join(__dirname, 'public')));

// Start the server
app.listen(port, () => {
    console.log(`Server running at http://localhost:${port}`);
});

```
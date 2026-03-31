# Ronny
body {
    font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
    background-color: #f4f4f9;
    color: #333;
    text-align: center;
    margin: 0;
    padding: 0;
    overflow-x: hidden;
}

header {
    background-color: #2c3e50;
    color: white;
    padding: 20px 0;
    margin-bottom: 30px;
}

main {
    max-width: 800px;
    margin: 0 auto;
    padding: 20px;
}

.video-container {
    margin-bottom: 40px;
}

/* Makes the video responsive */
.video-container iframe {
    max-width: 100%;
    border-radius: 8px;
    box-shadow: 0 4px 8px rgba(0,0,0,0.2);
}

.poll-container {
    background: white;
    padding: 20px;
    border-radius: 8px;
    box-shadow: 0 4px 8px rgba(0,0,0,0.1);
    margin-bottom: 40px;
    text-align: left;
    display: inline-block;
    width: 100%;
    max-width: 400px;
}

.poll-options {
    margin-bottom: 20px;
}

button {
    background-color: #3498db;
    color: white;
    border: none;
    padding: 10px 20px;
    font-size: 16px;
    border-radius: 5px;
    cursor: pointer;
    transition: background-color 0.3s ease;
}

button:hover {
    background-color: #2980b9;
}

.hidden {
    display: none;
    margin-top: 15px;
    font-weight: bold;
    color: #e74c3c;
}

/* Required for the runaway button to move freely */
.prank-container {
    height: 200px;
    position: relative;
}

#runaway-btn {
    background-color: #e74c3c;
    position: relative;
}

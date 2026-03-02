 <!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Birthday Surprise - Shahnaz Parvin</title>
    <link href="https://fonts.googleapis.com/css2?family=Dancing+Script:wght@700&family=Poppins:wght@300&display=swap" rel="stylesheet">
    <style>
        :root { --pink: #ffb7c5; --deep-pink: #d02090; --page-bg: rgba(255, 240, 245, 0.9); }
        * { margin: 0; padding: 0; box-sizing: border-box; }
        
        body { 
            height: 100vh; 
            display: flex; 
            justify-content: center; 
            align-items: center; 
            background: #000; 
            font-family: 'Poppins', sans-serif; 
            overflow: hidden; 
        }

        /* Fixed Background - Always Visible */
        .forest-bg { 
            position: fixed; 
            top: 0; left: 0; 
            width: 100%; height: 100%; 
            background: url('https://images.unsplash.com/photo-1522383225653-ed111181a951?q=80&w=2070&auto=format&fit=crop') no-repeat center center; 
            background-size: cover; 
            z-index: -2; 
            filter: brightness(0.7); 
        }

        /* Password Overlay */
        #lock-screen { 
            position: fixed; inset: 0; 
            background: rgba(0, 0, 0, 0.85); 
            z-index: 100; 
            display: flex; justify-content: center; align-items: center; 
            transition: 1s; 
        }
        #lock-screen.hidden { opacity: 0; pointer-events: none; }
        .pw-box { padding: 30px; background: white; border-radius: 20px; text-align: center; border: 3px solid var(--pink); }
        input { padding: 12px; border: 2px solid var(--pink); border-radius: 8px; margin: 15px 0; width: 100%; outline: none; }
        button { padding: 10px 25px; background: var(--deep-pink); color: white; border: none; border-radius: 8px; cursor: pointer; font-weight: bold; }

        /* 3D Flip Book Container */
        .book { 
            width: 320px; height: 450px; 
            position: relative; 
            perspective: 1500px; 
            z-index: 5;
        }

        .page { 
            position: absolute; 
            width: 100%; height: 100%; 
            top: 0; left: 0; 
            background: var(--page-bg); 
            border-radius: 0 15px 15px 0; 
            transform-origin: left; 
            transform-style: preserve-3d; 
            transition: transform 1.2s cubic-bezier(0.645, 0.045, 0.355, 1); 
            box-shadow: inset 3px 0 10px rgba(0,0,0,0.1), 5px 5px 15px rgba(0,0,0,0.3); 
            display: flex; flex-direction: column; justify-content: center; align-items: center; 
            padding: 25px; text-align: center; 
            backface-visibility: hidden; 
            cursor: pointer;
            border-left: 2px solid rgba(0,0,0,0.1);
        }
        
        .flipped { transform: rotateY(-180deg); }
        
        /* Elements inside pages */
        .photo-frame { 
            width: 240px; height: 240px; 
            border: 8px solid white; 
            border-radius: 10px; 
            overflow: hidden; 
            margin-bottom:
            

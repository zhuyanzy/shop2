<template>
    <view class="sphere-container">
        <view class="sphere-wrapper">
            <view class="sphere">
                <view class="sphere-glow"></view>
                <view class="sphere-inner"></view>
            </view>
            <view class="particles">
                <view class="particle" v-for="n in 120" :key="n" 
                    :style="{
                        top: getParticleTop(n),
                        left: getParticleLeft(n),
                        animationDelay: (n * 0.03) + 's'
                    }">
                </view>
            </view>
        </view>
    </view>
</template>

<script>
    export default {
        methods: {
            getParticleTop(n) {
                const theta = n * 0.3;
                const phi = n * 0.7;
                return (Math.sin(theta) * Math.cos(phi) * 48 + 50) + '%';
            },
            getParticleLeft(n) {
                const theta = n * 0.3;
                const phi = n * 0.7;
                return (Math.sin(theta) * Math.sin(phi) * 48 + 50) + '%';
            }
        }
    }
</script>

<style scoped>
    .sphere-container {
        position: fixed;
        top: 100rpx;
        right: 20rpx;
        width: 150px;
        height: 150px;
        z-index: 999;
        display: flex;
        align-items: center;
        justify-content: center;
        pointer-events: none;
    }
    .sphere-wrapper {
        position: relative;
        width: 100px;
        height: 100px;
        transform-style: preserve-3d;
        perspective: 1000px;
    }
    .sphere {
        position: absolute;
        width: 100px;
        height: 100px;
        border-radius: 50%;
        transform-style: preserve-3d;
        animation: sphereRotate 20s infinite linear;
    }
    .sphere-inner {
        position: absolute;
        width: 100%;
        height: 100%;
        border-radius: 50%;
        background: radial-gradient(circle at 30% 30%, #4a6fa5 0%, #16213e 50%, #0f3460 100%);
        box-shadow: 
            inset 0 0 50px rgba(102, 204, 255, 0.3),
            0 0 30px rgba(102, 204, 255, 0.2);
        transform-style: preserve-3d;
    }
    .sphere-inner::before {
        content: '';
        position: absolute;
        width: 200%;
        height: 200%;
        border-radius: 50%;
        background-image: 
            radial-gradient(rgba(255,255,255,0.05) 2px, transparent 2px),
            radial-gradient(rgba(255,255,255,0.03) 1px, transparent 1px);
        background-size: 40px 40px, 20px 20px;
        background-position: 0 0, 20px 20px;
        mix-blend-mode: screen;
        animation: sphereNoise 20s infinite linear;
    }
    .sphere-glow {
        position: absolute;
        width: 120px;
        height: 120px;
        border-radius: 50%;
        background: radial-gradient(circle at center, rgba(102, 204, 255, 0.4) 0%, transparent 70%);
        top: -10px;
        left: -10px;
        filter: blur(10px);
        animation: glowPulse 4s infinite ease-in-out;
    }
    .particles {
        position: absolute;
        width: 100%;
        height: 100%;
        transform-style: preserve-3d;
        animation: sphereRotate 20s infinite linear;
    }
    .particle {
        position: absolute;
        width: 2px;
        height: 2px;
        border-radius: 50%;
        background: #66ccff;
        box-shadow: 0 0 4px #66ccff;
        animation: particleFloat 6s infinite ease-in-out;
        transform: translate(-50%, -50%);
    }
    @keyframes sphereRotate {
        0% { transform: rotateY(0deg) rotateX(0deg); }
        100% { transform: rotateY(360deg) rotateX(10deg); }
    }
    @keyframes sphereNoise {
        0% { transform: rotate(0deg) translate(-25%, -25%); }
        100% { transform: rotate(360deg) translate(-25%, -25%); }
    }
    @keyframes glowPulse {
        0%, 100% { opacity: 0.6; }
        50% { opacity: 1; }
    }
    @keyframes particleFloat {
        0%, 100% { 
            transform: translate(-50%, -50%) scale(0.8);
            opacity: 0.5;
        }
        50% { 
            transform: translate(-50%, -50%) scale(1.2);
            opacity: 1;
        }
    }
</style>

<template>
  <view class="privacy-page">
    <!-- 顶部导航 -->
    <view class="header-section">
      <view class="header-nav">
        <text class="nav-link" @click="showLanguagePicker">🌐</text>
      </view>
      <view class="header-title">{{ t('tos.title') }}</view>
    </view>

    <view class="content-section">
      <view class="content-wrapper">
        <!-- 1. 接受与修改 -->
        <view class="section">
          <text class="section-title">{{ t('tos.sec1Title') }}</text>
          <view class="section-content">
            <view class="scope-list">
              <text>{{ t('tos.sec1P1') }}</text>
              <text>{{ t('tos.sec1P2') }}</text>
              <text>{{ t('tos.sec1P3') }}</text>
            </view>
          </view>
        </view>

        <!-- 2. 服务说明 -->
        <view class="section">
          <text class="section-title">{{ t('tos.sec2Title') }}</text>
          <view class="section-content">
            <view class="scope-list">
              <text>1、{{ t('tos.sec2P1') }}</text>
              <text>2、{{ t('tos.sec2P2') }}</text>
              <text>3、{{ t('tos.sec2P3') }}</text>
              <text>4、{{ t('tos.sec2P4') }}</text>
            </view>
          </view>
        </view>

        <!-- 3. 使用规则 -->
        <view class="section">
          <text class="section-title">{{ t('tos.sec3Title') }}</text>
          <view class="section-content">
            <view class="scope-list">
              <text>1、{{ t('tos.sec3P1') }}</text>
              <text>2、{{ t('tos.sec3P2') }}</text>
              <text>3、{{ t('tos.sec3P3') }}</text>
              <text>4、{{ t('tos.sec3P4') }}</text>
              <text>5、{{ t('tos.sec3P5') }}</text>
              <text>6、{{ t('tos.sec3P6') }}</text>
            </view>
          </view>
        </view>

        <!-- 4. 期限与终止 -->
        <view class="section">
          <text class="section-title">{{ t('tos.sec4Title') }}</text>
          <view class="section-content">
            <view class="scope-list">
              <text>1、{{ t('tos.sec4P1') }}</text>
              <text>2、{{ t('tos.sec4P2') }}</text>
              <text>3、{{ t('tos.sec4P3') }}</text>
              <text>4、{{ t('tos.sec4P4') }}</text>
            </view>
          </view>
        </view>

        <!-- 5. 违约责任 -->
        <view class="section">
          <text class="section-title">{{ t('tos.sec5Title') }}</text>
          <view class="section-content">
            <view class="scope-list">
              <text>{{ t('tos.sec5P1') }}</text>
            </view>
          </view>
        </view>

        <!-- 6. 争议解决 -->
        <view class="section">
          <text class="section-title">{{ t('tos.sec6Title') }}</text>
          <view class="section-content">
            <view class="scope-list">
              <text>{{ t('tos.sec6P1') }}</text>
            </view>
          </view>
        </view>

        <!-- 落款 -->
        <view class="section">
          <view class="section-content">
            <view class="scope-list">
              <text>{{ t('tos.company') }}</text>
              <text>{{ t('tos.date') }}</text>
            </view>
          </view>
        </view>
      </view>
    </view>
  </view>
</template>

<script setup>
import { useI18n } from 'vue-i18n'
const { t } = useI18n()
import { setLocale } from '@/i18n'
const showLanguagePicker  = () => {
	const langKeys = ['zh', 'en', 'es', 'pt', 'ja', 'ko']
	const langNames = [t('switchLang'), 'English', 'Español', 'Português', '日本語', '한국어']
	uni.showActionSheet({
		itemList: langNames,
		success: (res) => {
			const lang = langKeys[res.tapIndex]
			setLocale(lang)
		},
		fail: () => {}
	})
}
</script>


<style scoped>
	.privacy-page {
		min-height: 100vh;
		background-color: #ffffff;
	}

	/* Header Section */
	.header-section {
		background: linear-gradient(135deg, #4a4a4a 0%, #2d2d2d 100%);
		padding: 40rpx 30rpx 80rpx;
		padding-top: calc(40rpx + var(--status-bar-height, 0px));
		position: relative;
		overflow: hidden;
	}

	.header-nav {
		display: flex;
		justify-content: flex-end;
		align-items: center;
		gap: 30rpx;
		margin-bottom: 60rpx;
		position: relative;
		z-index: 1;
	}

	.nav-link {
		color: #ffffff;
		font-size: 28rpx;
		cursor: pointer;
		transition: opacity 0.3s;
		position: relative;
		padding-bottom: 5rpx;
	}

	.nav-link.active {
		font-weight: bold;
		opacity: 1;
	}

	.nav-link.active::after {
		content: '';
		position: absolute;
		bottom: 0;
		left: 0;
		right: 0;
		height: 3rpx;
		background-color: #ff0000;
	}

	.nav-link:not(.active) {
		opacity: 0.8;
	}

	.search-icon {
		color: #ffffff;
		font-size: 32rpx;
		margin-left: 20rpx;
	}

	.header-section::before {
		content: '';
		position: absolute;
		top: 0;
		left: 0;
		right: 0;
		bottom: 0;
		background:
			radial-gradient(circle at 20% 30%, rgba(60, 60, 60, 0.8) 0%, transparent 50%),
			radial-gradient(circle at 80% 70%, rgba(40, 40, 40, 0.6) 0%, transparent 50%);
		pointer-events: none;
	}

	.header-title {
		color: #ffffff;
		font-size: 72rpx;
		font-weight: 300;
		text-align: center;
		letter-spacing: 2rpx;
		position: relative;
		z-index: 1;
	}

	/* Content Section */
	.content-section {
		background-color: #ffffff;
		padding: 60rpx 40rpx;
	}

	.content-wrapper {
		max-width: 1200rpx;
		margin: 0 auto;
	}

	.main-title {
		display: block;
		font-size: 48rpx;
		font-weight: bold;
		color: #000000;
		margin-bottom: 40rpx;
		letter-spacing: 2rpx;
	}

	.intro-text {
		margin-bottom: 50rpx;
	}

	.intro-text text {
		display: block;
		font-size: 30rpx;
		line-height: 1.8;
		color: #333333;
		margin-bottom: 20rpx;
	}

	.section {
		margin-bottom: 50rpx;
	}

	.section-title {
		display: block;
		font-size: 36rpx;
		font-weight: bold;
		color: #000000;
		margin-bottom: 30rpx;
		margin-top: 40rpx;
		padding-bottom: 15rpx;
		border-bottom: 2rpx solid #e0e0e0;
	}

	.section-title:first-child {
		margin-top: 0;
	}

	.section-content {
		margin-bottom: 30rpx;
		margin-top: 20rpx;
	}

	.section-content text {
		display: block;
		font-size: 28rpx;
		line-height: 2;
		color: #333333;
		margin-bottom: 15rpx;
		text-indent: 0;
	}

	.section-content text:first-child {
		margin-top: 0;
	}

	.subsection-title {
		font-weight: bold;
		font-size: 30rpx;
		margin-top: 30rpx !important;
		margin-bottom: 20rpx !important;
		color: #000000;
		display: block;
	}

	.section-content .scope-list {
		margin-top: 10rpx;
		margin-left: 20rpx;
	}

	.section-content .scope-list text {
		display: flex;
		align-items: center;
		font-size: 28rpx;
		line-height: 2;
		color: #333333;
		margin-bottom: 8rpx;
		padding-left: 10rpx;
	}

	/* Responsive adjustments */
	@media screen and (max-width: 750rpx) {
		.header-title {
			font-size: 56rpx;
		}

		.content-section {
			padding: 40rpx 30rpx;
		}
	}
</style>
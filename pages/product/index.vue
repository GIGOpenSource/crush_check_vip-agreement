<template>
	<view class="page product-page">
		<!-- 顶部导航 -->
		<view class="nav-bar">
			<text class="nav-logo">GIG科技</text>
			<view class="nav-menu">
				<text class="nav-item" @click="goHome">首页</text>
				<text class="nav-item active">产品</text>
				<text class="nav-item" @click="goAbout">关于</text>
				<text class="nav-item" @click="goContact">联系</text>
				<text class="nav-item lang-item" @click="showLanguagePicker">🌐</text>
			</view>
		</view>
		
		<view class="inner">
			<view class="title">产品介绍</view>
			<view class="desc">
				这里是产品页面，你可以在这里补充更详细的产品说明、截图和功能介绍。
			</view>
		</view>
	</view>
</template>

<script>
	import { setLocale, getLocale, t } from '../../i18n'
	
	export default {
		data() {
			return {
				currentLang: getLocale() || 'zh'
			}
		},
		methods: {
			goHome() {
				uni.redirectTo({
					url: '/pages/index/index'
				})
			},
			goAbout() {
				uni.navigateTo({
					url: '/pages/about/index'
				})
			},
			goContact() {
				uni.redirectTo({
					url: '/pages/index/index'
				})
				// 回到首页后滚动到联系区域
				setTimeout(() => {
					uni.pageScrollTo({
						selector: '.footer',
						duration: 300
					})
				}, 300)
			},
			showLanguagePicker() {
				const langKeys = ['zh', 'en', 'es', 'pt', 'ja', 'ko']
				const langNames = [t('switchLang'), 'English', 'Español', 'Português', '日本語', '한국어']
				uni.showActionSheet({
					itemList: langNames,
					success: (res) => {
						const lang = langKeys[res.tapIndex]
						setLocale(lang)
						this.currentLang = lang
						uni.showToast({
							title: t('langChanged', { lang: langNames[res.tapIndex] }),
							icon: 'none',
							duration: 2000
						})
					},
					fail: () => {}
				})
			}
		}
	}
</script>

<style>
	.product-page {
		background-color: #f7f7f7;
		min-height: 100vh;
		font-family: -apple-system, BlinkMacSystemFont, "Helvetica Neue", Arial, "PingFang SC",
			"Hiragino Sans GB", "Microsoft YaHei", sans-serif;
		color: #111;
	}

	.nav-bar {
		padding: 40rpx 60rpx;
		display: flex;
		flex-direction: row;
		align-items: center;
		justify-content: space-between;
		border-bottom: 2rpx solid #e5e5e5;
		background-color: #ffffff;
	}

	.nav-logo {
		font-size: 32rpx;
		font-weight: 600;
	}

	.nav-menu {
		flex-direction: row;
		display: flex;
	}

	.nav-item {
		font-size: 26rpx;
		margin-left: 40rpx;
		color: #555;
	}

	.nav-item.active {
		color: #111;
		font-weight: 500;
	}

	.lang-item {
		font-size: 28rpx;
		cursor: pointer;
	}

	.inner {
		padding: 100rpx 40rpx;
		max-width: 900rpx;
		margin: 0 auto;
	}

	.title {
		font-size: 40rpx;
		font-weight: 600;
		margin-bottom: 30rpx;
	}

	.desc {
		font-size: 26rpx;
		color: #555;
		line-height: 1.8;
	}
</style>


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
              <text>{{ t('tos.sec2P1') }}</text>
              <text>{{ t('tos.sec2P2') }}</text>
              <text>{{ t('tos.sec2P3') }}</text>
              <text>{{ t('tos.sec2P4') }}</text>
            </view>
          </view>
        </view>

        <!-- 3. 使用规则 -->
        <view class="section">
          <text class="section-title">{{ t('tos.sec3Title') }}</text>
          <view class="section-content">
            <view class="scope-list">
              <text>{{ t('tos.sec3P1') }}</text>
              <text>{{ t('tos.sec3P2') }}</text>
              <text>{{ t('tos.sec3P3') }}</text>
              <text>{{ t('tos.sec3P4') }}</text>
              <text>{{ t('tos.sec3P5') }}</text>
              <text>{{ t('tos.sec3P6') }}</text>
            </view>
          </view>
        </view>

        <!-- 4. 期限与终止 -->
        <view class="section">
          <text class="section-title">{{ t('tos.sec4Title') }}</text>
          <view class="section-content">
            <view class="scope-list">
              <text>{{ t('tos.sec4P1') }}</text>
              <text>{{ t('tos.sec4P2') }}</text>
              <text>{{ t('tos.sec4P3') }}</text>
              <text>{{ t('tos.sec4P4') }}</text>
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
</script>
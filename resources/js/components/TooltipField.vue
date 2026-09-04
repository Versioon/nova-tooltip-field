<template>
  <div>
    <Tooltip
        @tooltip-show="fetchOnce"
        :disabled="!fieldValue"
        :triggers="triggers"
        :distance="distance"
        :skidding="skidding"
        :popperTriggers="triggers"
        :placement="placement"
        :theme="theme"
        :preventOverflow="preventOverflow"
        :auto-hide="autoHide"
        :boundary="boundary"
    >
        <CopyButton
            v-if="copyable && fieldValue"
            @click.prevent.stop="copy">
            <Icon v-if="tooltipIcon"
                :type="tooltipIconType"
                :name="tooltipIcon"
                class="inline-block"
                :class="!tooltipTriggerIconStylingAsInlineStyle ? tooltipTriggerIconStyling : null"
                :style="tooltipTriggerIconStylingAsInlineStyle ? tooltipTriggerIconStyling : null"/>

            <div v-if="title"
                v-html="title"
                :class="!tooltipTriggerTextStylingAsInlineStyle ? tooltipTriggerTextStyling : null"
                :style="tooltipTriggerTextStylingAsInlineStyle ? tooltipTriggerTextStyling : null"
                ></div>
        </CopyButton>

        <div v-else class="inline-flex items-center gap-2">
            <Icon v-if="tooltipIcon"
                :type="tooltipIconType"
                :name="tooltipIcon"
                class="inline-block"
                :class="!tooltipTriggerIconStylingAsInlineStyle ? tooltipTriggerIconStyling : null"
                :style="tooltipTriggerIconStylingAsInlineStyle ? tooltipTriggerIconStyling : null"/>

            <div v-if="title"
                v-html="title"
                :class="!tooltipTriggerTextStylingAsInlineStyle ? tooltipTriggerTextStyling : null"
                :style="tooltipTriggerTextStylingAsInlineStyle ? tooltipTriggerTextStyling : null"
                ></div>
        </div>
        <template #content>
            <TooltipContent :max-width="width">
                <span v-html="fieldValue"></span>
            </TooltipContent>
        </template>
    </Tooltip>
  </div>
</template>

<script>
import { Icon } from 'laravel-nova-ui'
import { CopiesToClipboard } from 'laravel-nova'

export default {
    components: {
        Icon,
    },
    mixins: [CopiesToClipboard],
    props: ['field'],

    computed: {
        copyable() {
            return this.field.copyable || false
        },
        width() {
            return this.field.maxWidth || 300
        },
        theme() {
            return this.field.theme || 'plain'
        },
        preventOverflow() {
            return this.field.preventOverflow || true
        },
        autoHide() {
            return this.field.autoHide || true
        },
        triggers() {
            return this.field.triggers || ['hover']
        },
        placement() {
            return this.field.placement || 'top-start'
        },
        distance() {
            return this.field.distance || 0
        },
        skidding() {
            return this.field.skidding || 3
        },
        boundary() {
            return this.field.boundary || 'window'
        },
        title() {
            return this.field.tooltip || null
        },
        tooltipIcon() {
            return this.field.tooltipIcon || null
        },
        tooltipIconType() {
            return this.field.tooltipIconType || 'solid'
        },
        tooltipTriggerTextStyling() {
            return this.field.tooltipTriggerTextStyling || 'text-gray-500 dark:text-gray-400'
        },
        tooltipTriggerTextStylingAsInlineStyle() {
            return this.field.tooltipTriggerTextStylingAsInlineStyle || false
        },
        tooltipTriggerIconStyling() {
            return this.field.tooltipTriggerIconStyling || 'text-gray-500 dark:text-gray-400'
        },
        tooltipTriggerIconStylingAsInlineStyle() {
            return this.field.tooltipTriggerIconStylingAsInlineStyle || false
        },
        fieldValue() {
            return this.field.displayedAs || this.field.value
        },
    },

    methods: {
        copy() {
            this.copyValueToClipboard(this.field.value)
        },
    }
}
</script>

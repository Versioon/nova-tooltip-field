<template>
    <PanelItem :index="index" :field="field">
        <template #value>
            <div v-if="fieldValue" v-html="fieldValue"></div>
            <p v-else>&mdash;</p>
        </template>
    </PanelItem>
</template>

<script>
export default {
    props: ['index', 'resource', 'resourceName', 'resourceId', 'field'],

    computed: {
        fieldValue() {
            return this.field.displayedAs || this.field.value
        },
    },
}
</script>

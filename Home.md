Welcome to the spring wiki!

package com.tracxn.annotation

import java.lang.annotation.Retention
import java.lang.annotation.RetentionPolicy

/**
 * Created by bhawna on 4/21/17.
 */
@Retention(RetentionPolicy.RUNTIME)
public @interface Monitoring {
    public String monitoringEventType() ;

}
--------------
package com.tracxn.spring.conf

import com.tracxn.annotation.Monitoring
import com.tracxn.logevent.LogEventProducer
import com.tracxn.logevent.constants.LogEventLevel
import com.tracxn.logevent.constants.LogEventType
import org.aspectj.lang.ProceedingJoinPoint
import org.aspectj.lang.annotation.Around
import org.aspectj.lang.annotation.Aspect
import org.aspectj.lang.reflect.MethodSignature
import org.springframework.boot.autoconfigure.condition.ConditionalOnProperty
import org.springframework.stereotype.Component

import java.lang.reflect.Method

/**
 * Created by bhawna on 4/21/17.
 */
@Aspect
@Component
//@ConditionalOnProperty(
//        name =    "${application.enableMonitoring}",
//        value = "true",
//        matchIfMissing = true
//)
public class MonitoringAspect {

    @Around(value = "@within(com.tracxn.annotation.Monitoring) ||@annotation(com.tracxn.annotation.Monitoring)")
    def logMethod(ProceedingJoinPoint proceedingJoinPoint){
        String monitoringEventType = getMonitoringEventType(proceedingJoinPoint)
        def logEventTracker = LogEventProducer.getLogger(monitoringEventType)
        def returnValue
        long startTime = System.currentTimeMillis();
        long elapsed;
        try {
            returnValue = proceedingJoinPoint.proceed();
            elapsed = System.currentTimeMillis() - startTime;

        } catch (Throwable e) {
            e.printStackTrace();
            throw e
        }
        def logMap = [:]
        logMap['className'] = proceedingJoinPoint.getSignature().getDeclaringTypeName()
        logMap['methodName'] = proceedingJoinPoint.getSignature().getName()
        logMap['totalTime'] = elapsed
        println(logMap)
        logEventTracker.setLogLevel(LogEventLevel.INFO).setMessage(logMap).log();

        return returnValue
    }

    private String getMonitoringEventType(ProceedingJoinPoint proceedingJoinPoint) {
        MethodSignature signature = (MethodSignature) proceedingJoinPoint.getSignature()
        String methodName = signature.getMethod().getName();
        Class<?>[] parameterTypes = signature.getMethod().getParameterTypes();
        Monitoring monitoringAnnotation = proceedingJoinPoint.getTarget().getClass().getMethod(methodName, parameterTypes).getAnnotation(Monitoring.class);
//signature.getMethod().getAnnotation(Monitoring.class);

        if (!monitoringAnnotation)
            monitoringAnnotation = signature.getDeclaringType().getAnnotation(Monitoring.class)
        return monitoringAnnotation.monitoringEventType()
    }
}
